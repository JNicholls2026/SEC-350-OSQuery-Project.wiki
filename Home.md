# Overview and Pros + Cons

# Configuration Guide

## web01 Install

```
curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery
```

```
sudo dnf config-manager --ad-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo
```

```
dnf repolist | grep osquery
```

![image](https://github.com/user-attachments/assets/890c8543-986d-4e0f-9d2d-cc95eeb30f9a)

```
curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery
```

```
dnf --enablerepo osquery-s3-rpm-repo install osquery -y
```

```
osqueryctl start osqueryd

osqueryctl stop osqueryd

osqueryctl restart osqueryd
```

## Running osquery in standalone mode

Run without arguments to go to the shell prompt

```
osqueryi
```
## Osquery Daemon Config 

## Wazuh Config

Enabling Osquery on Wazuh

1. Open the Wazuh Dashboard

Wazuh - Settings - Modules

2. Scroll Down and under Threat Detection and Response enable Osquery:

