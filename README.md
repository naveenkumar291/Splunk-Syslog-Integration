# Splunk-Syslog-Integration
At first, install the syslog service on the Linux system to enable centralized logging and log management.
<img width="1125" height="584" alt="image" src="https://github.com/user-attachments/assets/f9bd9467-d9dd-4a6c-bae1-ce693bf2c685" />

Now set up Splunk and access the Splunk web portal.
<img width="1125" height="589" alt="image" src="https://github.com/user-attachments/assets/d48ab4ad-389b-4ab7-9990-4591515292ad" />
<img width="1125" height="591" alt="image" src="https://github.com/user-attachments/assets/bda017a5-8304-41cd-b7db-f89a6fa06ce1" />

Create a new index named “Linux”
<img width="1125" height="713" alt="image" src="https://github.com/user-attachments/assets/a98ecab1-6cf4-4c3e-b01d-ecfd9a29cda9" />
<img width="1125" height="714" alt="image" src="https://github.com/user-attachments/assets/f3caebac-f713-4d35-a00d-d122d5758989" />

After this, configure the syslog service to forward logs to Splunk.
<img width="1125" height="147" alt="image" src="https://github.com/user-attachments/assets/c246d515-3abc-47f4-9a44-e82f6266e1ea" />
<img width="1125" height="258" alt="image" src="https://github.com/user-attachments/assets/546f2317-92cb-4b02-b8d8-1faf6618eaf3" />
<img width="1125" height="239" alt="image" src="https://github.com/user-attachments/assets/358b2dc2-73d0-4bcb-9c99-d0f9c9e45605" />

Since SSH logs are stored in the systemd journal in binary format, forward these SSH logs from systemd-journald to rsyslog.
<img width="1125" height="584" alt="image" src="https://github.com/user-attachments/assets/de43f9c3-fc60-451c-ba53-4a0489b62062" />

For the regex, use the following pattern:
 ^(?<host>\S+) (?<process>\w+)\[(?<pid>\d+)\]: (?<message>.*) After applying the regex, retrieve the SSH logs using SPL.
<img width="1125" height="708" alt="image" src="https://github.com/user-attachments/assets/79f3ce83-7901-4fd4-a5b0-c81636025020" />

Now retrieve the SSH logs using SPL.
<img width="1125" height="709" alt="image" src="https://github.com/user-attachments/assets/e9ebb07e-9f1a-4bf5-8462-5088d70c9eef" />

Now filter the SSH brute-force activity using appropriate detection logic.
<img width="1125" height="702" alt="image" src="https://github.com/user-attachments/assets/a7793e4f-8093-4f7c-96f1-399fe8ad0a29" />

With this, we create a customized dashboard for the Linux system.
<img width="1125" height="702" alt="image" src="https://github.com/user-attachments/assets/535a8c66-ddbe-4a91-aec9-5449d4a191b4" />

Now add SSH failed login attempt filtering using Search and Reporting, and save it as a panel on the dashboard.
<img width="1125" height="703" alt="image" src="https://github.com/user-attachments/assets/ad1d4dec-47f0-49c6-b1db-5dd582a7bfbc" />

Now configure alerting for SUDO activity.
<img width="1125" height="702" alt="image" src="https://github.com/user-attachments/assets/48bda969-3e22-4637-8f13-59bf6a649912" />
<img width="1125" height="705" alt="image" src="https://github.com/user-attachments/assets/a7fcf3a0-ada9-4e9a-a3dd-d6b1e4e86d32" />

In conclusion, this implementation successfully integrates Linux syslog with Splunk to enable centralized log collection, monitoring, and analysis. By forwarding system and SSH logs to Splunk, applying regex-based parsing, and using SPL for filtering and detection, critical security events such as SSH brute-force attempts and SUDO activities can be effectively identified. The creation of a customized dashboard and alerting mechanisms enhances visibility into system behavior and strengthens overall security monitoring for the Linux environment.
