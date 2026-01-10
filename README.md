# SOC Investigation: Phishing Analysis (Targeted PayPal Scam)

##  Scenario & Challenge
**Source:** LetsDefend  
**Scenario:** Following a potential data leak, a suspicious PayPal email written in German was received. As a SOC Analyst, I performed a forensic deep-dive to determine if this was a legitimate communication or a targeted phishing attempt.

![01 Email View](screenshots/01-email-view.png)

---

##  Investigation Steps

### 1. Header Analysis (The "Truth" in Source Code)
I used Mozilla Thunderbird's "Message Source" view to identify the true SMTP origin, bypassing the spoofed display name.

* **Displayed Sender:** P.A.Y.P.A.L
* **Actual Sender Address:** `IHKHJMFEWW@kodehexa.net`
* **Return-Path:** `bounce@rjttznyzjjzydnillquh.designclub.uk.com`
* **Analyst Finding:** The Return-Path is a high-fidelity Indicator of Compromise (IOC) as it has no affiliation with PayPal.

![02 Email Headers](screenshots/02-email-headers.png)

### 2. URL Discovery & Domain Identification
By inspecting the raw HTML source of the email, I identified the destination of the "Activate Delivery" button.

* **Malicious URL:** `https://storage.googleapis.com/hqvoqzatqthj/aemmfcykxeo.html`
* **Domain:** `storage.googleapis.com`
* **Technique:** The attacker is "Living off the Land" by hosting the phishing page on Google Cloud Storage to bypass reputation-based filters.

![Malicious URL Extraction](screenshots/03-malicious-url.png)

### 3. Threat Intelligence Verification
I cross-referenced the extracted URL and the domain's SHA-256 hash with **VirusTotal** to confirm malicious intent.

* **Result:** Multiple security vendors flagged the infrastructure as a credential-harvesting site.

![VirusTotal Analysis](screenshots/04-virustotal-results.png)

---

## 📊 Indicators of Compromise (IOCs)

| Type | Value |
| :--- | :--- |
| **Suspect Sender** | `IHKHJMFEWW@kodehexa.net` |
| **Return-Path** | `bounce@rjttznyzjjzydnillquh.designclub.uk.com` |
| **Phishing Domain** | `storage.googleapis.com` |
| **Malicious URL** | `https://storage.googleapis.com/hqvoqzatqthj/aemmfcykxeo.html` |

---

##  Final Challenge Answers
* **What is the return path of the email?** `bounce@rjttznyzjjzydnillquh.designclub.uk.com`
* **What is the domain name of the URL?** `storage.googleapis.com`
* **Is the email malicious?** Yes, confirmed phishing.

---

##  Key Takeaways for SOC Work
1. **Source Code is Key:** Never rely on the GUI display name. The message source reveals the actual routing.
2. **Cloud Infrastructure Abuse:** Recognizing that attackers use Google/AWS/Azure domains is critical for modern detection.
3. **Forensic Documentation:** Maintaining clear screenshots of headers and hashes is essential for incident reporting and legal evidence.
