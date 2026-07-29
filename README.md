# vm_secureboot_update

Microsoft Secure Boot Certificate Update Runbook (Ubuntu 20.04 - Google Compute Engine) 

Purpose 

This document describes the procedure for updating the Microsoft Secure Boot certificates (KEK and DB) on a Google Compute Engine Ubuntu 20.04 Shielded VM before the Microsoft Secure Boot certificate expiration. 

 

Prerequisites 

Before starting the update, ensure the following: 

A snapshot of the VM has been created. 

The update is first tested on a non-production VM or a VM restored from a snapshot. 

Secure Boot is enabled. 

Invalid APT repositories have been disabled. 

apt update completes successfully. 

efitools is installed. 

Test VM used: 

prod-bastion-bkp-20260707-091209 
 

 

Step 1 – Verify Secure Boot Status 

Run: 

mokutil --sb-state 
 

Expected output: 

SecureBoot enabled 
 

 

Step 2 – Verify Existing Certificates 

Check whether the Microsoft 2023 certificates already exist. 

sudo efi-readvar -v KEK | grep "KEK 2K CA 2023" 
 
sudo efi-readvar -v db | grep "UEFI CA 2023" 
 

If no output is returned, the VM requires the certificate update. 

 

Step 3 – Download the Microsoft DB Update 

cd /tmp 
 
wget https://github.com/microsoft/secureboot_objects/raw/refs/heads/main/PostSignedObjects/Optional/DB/amd64/DBUpdate3P2023.bin 
 

Verify: 

ls -lh DBUpdate3P2023.bin 
 

 

Step 4 – Update the DB Certificate 

Remove immutable attribute: 

sudo chattr -i /sys/firmware/efi/efivars/db-* 
 

Apply the update: 

sudo efi-updatevar -a -f DBUpdate3P2023.bin db 
 

Restore immutable attribute: 

sudo chattr +i /sys/firmware/efi/efivars/db-* 
 

 

Step 5 – Download the Google KEK Update Package 

cd /tmp 
 
wget https://fwupd.org/downloads/1953fae13600a35944e93cd244476a6f6ce5fdbf620709b2f6f378fac2ae3bef-KEK-google_compute_engine.cab 
 

 

Step 6 – Install gcab 

sudo apt install gcab -y 
 

 

Step 7 – Extract the KEK Update 

gcab --extract 1953fae13600a35944e93cd244476a6f6ce5fdbf620709b2f6f378fac2ae3bef-KEK-google_compute_engine.cab 
 

Verify: 

ls 
 

Expected file: 

kek2023update.bin 
 

 

Step 8 – Verify SHA256 Checksum 

sha256sum kek2023update.bin 
 

Expected checksum: 

99e340f5cfd7aa3698f80237b51e460fc6367111876f39b4a9e1d1aa495d5eaf 
 

Proceed only if the checksum matches. 

 

Step 9 – Update the KEK Certificate 

Remove immutable attribute: 

sudo chattr -i /sys/firmware/efi/efivars/KEK-* 
 

Apply the update: 

sudo efi-updatevar -a -f kek2023update.bin KEK 
 

Restore immutable attribute: 

sudo chattr +i /sys/firmware/efi/efivars/KEK-* 
 

 

Step 10 – Reboot the VM 

sudo reboot 
 

 

Step 11 – Verify the Update 

After reboot: 

sudo efi-readvar -v KEK | grep "KEK 2K CA 2023" 
 
sudo efi-readvar -v db | grep "UEFI CA 2023" 
 

Expected result: 

Both commands should display the Microsoft 2023 certificates. 

Verify Secure Boot is still enabled: 

mokutil --sb-state 
 

Expected output: 

SecureBoot enabled 
 

 

Step 12 – Post-Update Validation 

Verify: 

VM boots successfully. 

SSH access is available. 

All application services are running. 

System logs contain no boot-related errors. 

Secure Boot remains enabled. 

Microsoft 2023 KEK and DB certificates are present. 

 

The Secure Boot certificate update is successfully completed. 

The repository configurations have been updated with valid repository URLs and GPG signing keys. 

 

References 

Google Cloud – Microsoft Secure Boot Certificate Update: 

https://docs.cloud.google.com/compute/docs/security/ms-secure-boot-certificates-update 

Google Cloud – Microsoft Secure Boot Certificate Expiration: 

https://docs.cloud.google.com/compute/docs/security/ms-secure-boot-certificates-expiration 

 
