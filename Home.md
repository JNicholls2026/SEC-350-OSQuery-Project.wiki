# Overview and Pros + Cons

## Pros

### Visibility

### Compliance

### Standardization

### Security

### Wazuh

## Cons

### Pain to Implement

### High Data Storage Costs

### Complex

### Resource Impact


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

![image](https://github.com/user-attachments/assets/f72b82b9-fb96-4950-b907-5603d11c72c5)

## Running osquery in standalone mode

Run without arguments to go to the shell prompt

```
osqueryi
```

![image](https://github.com/user-attachments/assets/1f02804a-e31b-441b-b885-b61e36cfbd6e)

![image](https://github.com/user-attachments/assets/4520e662-56c2-47ea-8750-6e945a5454e3)

![image](https://github.com/user-attachments/assets/bf3c0d32-7441-42ed-b4d3-d5df7b8b856a)


***
## Wazuh installtion

![image](https://github.com/user-attachments/assets/f40780ef-7ce5-468d-9099-ea9e221eb2f2)

![image](https://github.com/user-attachments/assets/87ebc576-92c0-48e3-a48d-73ff63de69a4)

![image](https://github.com/user-attachments/assets/9893f8bb-7bc0-4b6a-adbf-f6153804cd56)



![image](https://github.com/user-attachments/assets/5362ceb9-0684-4b63-b603-c1066a0d64ef)



## Osquery Daemon Config 
![image](https://github.com/user-attachments/assets/49325b48-ebdd-4e95-8640-db6f16452f93)
## Wazuh Config

Enabling Osquery on Wazuh

1. Open the Wazuh Dashboard

Wazuh - Settings - Modules

2. Scroll Down and under Threat Detection and Response enable Osquery:

