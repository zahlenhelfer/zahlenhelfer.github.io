---
title: "Tip: Container-Logs im Griff - warum das kubelet rotiert und nicht logrotate"
date: 2026-12-08 18:00:00 +0100
categories: [kubernetes]
tags: [k8s, kubelet, logging, kubeadm, ansible, de]
mermaid: false
published: true
render_with_liquid: "false"
permalink: /:year/:month/:day/:title:output_ext
---

> "Disk full" ist auch nur ein anderes Wort für "Logging funktioniert".

Bei meinen Trainings kommt die Frage zuverlässig irgendwann zwischen Kaffee und Mittag: _"Wo stelle ich eigentlich ein, wie groß die Container-Logs werden dürfen?"_ Die erste Antwort im Raum ist meistens `logrotate`. Die zweite ist meistens "irgendwas bei containerd". Beide sind knapp daneben.

## TL:DR;

- Container-Logs (stdout/stderr) landen unter `/var/log/pods/…`, **rotiert werden sie aber vom kubelet**.
- Gesteuert wird das über die `KubeletConfiguration`: `containerLogMaxSize` (Default `10Mi`) und `containerLogMaxFiles` (Default `5`).
- Seit Kubernetes v1.35 geht das besonders sauber über ein **Drop-in-Verzeichnis** (`--config-dir`).

## Das Problem: Logs wachsen, Nodes nicht

Jeder Container, der fröhlich nach stdout schreibt, erzeugt auf dem Node eine Datei. Der Container-Runtime (containerd, CRI-O) schreibt sie, aber er räumt sie nicht auf. Das übernimmt das kubelet - mit Defaults, die für eine Demo-App reichen, für einen gesprächigen Java-Service mit DEBUG-Level aber eher sportlich sind.

Zwei Dinge passieren dann gerne:

- Die Logs sind **zu klein**: `kubectl logs` zeigt nur ein paar Minuten Historie, und Log-Shipper wie Fluent Bit verpassen Zeilen, weil schneller rotiert wird, als sie lesen.
- Die Logs sind **zu groß**: Der Node läuft in `DiskPressure`, und das kubelet fängt an, Pods zu evicten. Ironischerweise wegen der Logs, die Dir erklären sollten, warum Pods verschwinden.

Wichtig für die Erwartungshaltung: `kubectl logs` liest immer nur die **aktuelle** Datei. Was rotiert ist, siehst Du über die API nicht mehr [Quelle: [Kubernetes Docs - Log rotation](https://kubernetes.io/docs/concepts/cluster-administration/logging/#log-rotation)].

## Die Lösung: Das kubelet konfigurieren

Vier Parameter in der `KubeletConfiguration` sind relevant:

| Parameter | Default | Was er tut |
|---|---|---|
| `containerLogMaxSize` | `10Mi` | Maximale Größe der aktiven Logdatei vor der Rotation |
| `containerLogMaxFiles` | `5` | Maximale Anzahl Logdateien pro Container (mindestens 2!) |
| `containerLogMaxWorkers` | `1` | Wie viele Rotationen parallel laufen dürfen |
| `containerLogMonitorInterval` | `10s` | Wie oft das kubelet nachschaut, ob rotiert werden muss |

Bevor Du jetzt großzügig `500Mi` einträgst, einmal kurz rechnen:

```
Pods × Container pro Pod × containerLogMaxSize × containerLogMaxFiles
110  × 2                 × 50Mi                × 5                    ≈ 55 GiB
```

55 GiB nur für Logs im Worst Case. Das will man vorher wissen und nicht erst, wenn `nodefs.available` unter die Eviction-Schwelle fällt. GKE erzwingt übrigens, dass Größe × Anzahl maximal 1 % des Node-Speichers betragen darf [Quelle: [GKE NodeKubeletConfig](https://cloud.google.com/kubernetes-engine/docs/reference/rest/v1beta1/NodeKubeletConfig)] - keine schlechte Faustregel.

## Ein Beispiel: Schritt für Schritt

Je nachdem, wie Dein Cluster gebaut ist, gibt es zwei Wege. Such Dir einen aus - nicht beide gleichzeitig.

### Variante A: kubeadm-Cluster über die ConfigMap

Bei kubeadm ist die ConfigMap `kubelet-config` in `kube-system` die eigentliche Quelle der Wahrheit. Die `/var/lib/kubelet/config.yaml` auf dem Node ist nur das, was kubeadm daraus generiert hat. Wer dort von Hand editiert, wird beim nächsten `kubeadm upgrade` freundlich, aber bestimmt überschrieben. Also gleich an der richtigen Stelle anfangen [Quelle: [kubeadm reconfigure](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-reconfigure/)].

**1.** Die ConfigMap einmal clusterweit anpassen:

```bash
kubectl -n kube-system edit configmap kubelet-config
```

```yaml
# im Abschnitt data.kubelet der ConfigMap ergänzen
containerLogMaxSize: 50Mi
containerLogMaxFiles: 5
containerLogMaxWorkers: 2
```

**2.** Das kubelet liest die ConfigMap nicht live. Auf jedem Node holt `kubeadm` sie ab und schreibt daraus die lokale `config.yaml` neu:

```bash
sudo kubeadm upgrade node phase kubelet-config
```

**3.** Das kubelet neu starten:

```bash
sudo systemctl restart kubelet
```

Neue Nodes bekommen die Werte beim `kubeadm join` automatisch mit - um die musst Du Dich nicht kümmern.

Zwei Hinweise noch:

- Die Phase schreibt die **komplette** `config.yaml` neu. Lokale Handarbeit auf einzelnen Nodes ist danach weg. Node-spezifisches gehört bei kubeadm in `--patches` oder `/var/lib/kubelet/kubeadm-flags.env`.
- Wenn Du vorsichtig sein willst (solltest Du), setz die Werte erst auf **einem** Node direkt in `/var/lib/kubelet/config.yaml`, starte das kubelet neu und prüf das Ergebnis wie unten beschrieben. Das ist Dein Canary - danach erst die ConfigMap und der Rollout.

Und falls Du den Cluster mit `kubeadm init --config` aus Git baust: Werte dort in der `KubeletConfiguration` nachziehen, sonst driftet Deine Quelle von der ConfigMap weg.

Die alten Flags `--container-log-max-size` und `--container-log-max-files` gibt es noch, sie sind aber deprecated. Flags und Config-Datei zu mischen ist ein zuverlässiger Weg zu einem sehr langen Nachmittag.

### Variante B: Drop-in-Verzeichnis (mein Favorit)

Seit v1.35 ist `--config-dir` GA [Quelle: [Kubernetes Blog - v1.35 Drop-in Directory GA](https://kubernetes.io/blog/2025/12/22/kubernetes-v1-35-kubelet-config-drop-in-directory-ga)]. Die Basis-Config bleibt unangetastet, Du legst nur eine kleine Datei daneben. Perfekt für Ansible oder Image-Builds.

**1.** Dem kubelet das Verzeichnis mitgeben (bei kubeadm über `/etc/default/kubelet` bzw. `/etc/sysconfig/kubelet`):

```bash
KUBELET_EXTRA_ARGS="--config-dir=/etc/kubernetes/kubelet.conf.d"
```

**2.** Die Drop-in-Datei anlegen. Achtung: Die Endung **muss** `.conf` sein, sonst wird sie still ignoriert. Die Dateien werden alphanumerisch sortiert gemerged, die letzte gewinnt [Quelle: [Kubernetes Docs - kubelet config file](https://kubernetes.io/docs/tasks/administer-cluster/kubelet-config-file/)]:

```yaml
# /etc/kubernetes/kubelet.conf.d/90-log-rotation.conf
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
containerLogMaxSize: 50Mi
containerLogMaxFiles: 5
containerLogMaxWorkers: 2
```

**3.** kubelet neu starten - fertig.

Wer das nicht von Hand auf 20 Nodes machen will (also alle), nimmt Ansible:

```yaml
- name: Deploy kubelet log-rotation drop-in
  ansible.builtin.copy:
    dest: /etc/kubernetes/kubelet.conf.d/90-log-rotation.conf
    mode: "0644"
    content: |
      apiVersion: kubelet.config.k8s.io/v1beta1
      kind: KubeletConfiguration
      containerLogMaxSize: "{{ kubelet_log_max_size | default('50Mi') }}"
      containerLogMaxFiles: {{ kubelet_log_max_files | default(5) }}
  notify: Restart kubelet
```

## Prüfen: Glauben ist gut, configz ist besser

**1.** Die effektive Konfiguration direkt über die API abfragen - ohne SSH auf den Node:

```bash
kubectl get --raw "/api/v1/nodes/<node>/proxy/configz" \
  | jq '.kubeletconfig | {containerLogMaxSize, containerLogMaxFiles, containerLogMaxWorkers}'
# {
#   "containerLogMaxSize": "50Mi",
#   "containerLogMaxFiles": 5,
#   "containerLogMaxWorkers": 2
# }
```

**2.** Die Rotation live erleben (bitte nur im Testcluster, der Pod ist mit Absicht laut):

```bash
kubectl run logspam --image=busybox --restart=Never -- \
  sh -c 'while true; do head -c 1048576 /dev/urandom | base64; sleep 1; done'
```

**3.** Auf dem Node zuschauen:

```bash
watch -n2 'ls -lh /var/log/pods/default_logspam_*/logspam/'
# 0.log
# 0.log.20261208-180412
# 0.log.20261208-180355.gz
# ...
```

Die neueste rotierte Datei bleibt unkomprimiert, damit der Log-Shipper sie noch zu Ende lesen kann; alles Ältere wird gzip-komprimiert. Mehr als `containerLogMaxFiles` Dateien siehst Du nie.

**4.** Aufräumen:

```bash
kubectl delete pod logspam
```

## Zusammenfassung

1. Container-Logs rotiert das **kubelet**, nicht logrotate und nicht der Container-Runtime.
2. `containerLogMaxSize` und `containerLogMaxFiles` bestimmen das Budget pro Container - vorher hochrechnen, sonst gibt es DiskPressure.
3. Auf kubeadm-Clustern die ConfigMap `kubelet-config` anpassen und per `kubeadm upgrade node phase kubelet-config` ausrollen, ab v1.35 lieber gleich das Drop-in-Verzeichnis nutzen.
4. Node-lokale Logs sind ein Puffer, kein Archiv. Aufbewahrung gehört in ein zentrales Log-Backend.

Denkt mal für Euch durch: Wisst Ihr, wie lange Eure Nodes einen Ausfall des Log-Shippers überbrücken können, bevor die erste Zeile verloren geht?

## Quellen und Weiterlesen

- [Kubernetes Docs - Logging Architecture / Log rotation](https://kubernetes.io/docs/concepts/cluster-administration/logging/#log-rotation)
- [Kubernetes Docs - Set Kubelet Parameters Via A Configuration File](https://kubernetes.io/docs/tasks/administer-cluster/kubelet-config-file/)
- [Kubernetes Blog - v1.35: Kubelet Configuration Drop-in Directory Graduates to GA](https://kubernetes.io/blog/2025/12/22/kubernetes-v1-35-kubelet-config-drop-in-directory-ga)
- [Kubernetes Docs - Reconfiguring a kubeadm cluster](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-reconfigure/)
- [GKE - NodeKubeletConfig Reference](https://cloud.google.com/kubernetes-engine/docs/reference/rest/v1beta1/NodeKubeletConfig)
