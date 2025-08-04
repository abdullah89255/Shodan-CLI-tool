# Shodan-CLI-tool
Great! Since you're asking **how to use the Shodan CLI tool**, I'll guide you through it step-by-step with **detailed examples** for each feature. These will help you search, analyze, and automate tasks with Shodan from the terminal on Kali Linux.

---

## ✅ Step 1: Install and Set Up Shodan

### 🔹 Installation

```bash
sudo apt update
sudo apt install python3-pip -y
pip3 install --upgrade shodan
```

### 🔐 Set API key (from your [Shodan account](https://account.shodan.io/))

```bash
shodan init YOUR_API_KEY_HERE
```

---

## ✅ Step 2: Full List of Commands with Detailed Examples

---

### 🔍 1. **Search Shodan Database**

#### 🔹 Basic search

```bash
shodan search apache
```

This shows IPs of devices running Apache.

#### 🔹 Advanced search with filters

```bash
shodan search "nginx country:BD city:Dhaka port:80"
```

* `nginx` = what you're searching for
* `country:BD` = Bangladesh
* `city:Dhaka` = Dhaka only
* `port:80` = only HTTP servers

**🔎 Common filters:**

| Filter      | Description                       |
| ----------- | --------------------------------- |
| `country:`  | Country code (e.g., `US`, `BD`)   |
| `city:`     | City name                         |
| `port:`     | Specific port                     |
| `org:`      | Organization / ISP                |
| `hostname:` | Match part of domain              |
| `net:`      | IP range (e.g., `192.168.1.0/24`) |

---

### 🧠 2. **Get Full Info on a Host (IP Address)**

```bash
shodan host 8.8.8.8
```

Outputs:

* Open ports
* Services
* Location
* ISP
* Vulnerabilities (if available)

---

### 🌐 3. **Check Your Own IP Address**

```bash
shodan myip
```

Shows your current public IP address.

---

### 🌎 4. **Check Internet-Wide Trends (Top Services)**

```bash
shodan stats apache country:US
```

This shows the top ports, ISPs, and services related to `apache` in the US.

---

### 🗂️ 5. **Save Search Results to a File**

```bash
shodan search apache --limit 100 --save apache-results
```

Saves the first 100 results to a file in `.shodan/`.

Then to download as JSON:

```bash
shodan download apache-results
```

To convert saved results into readable JSON:

```bash
shodan convert apache-results.json.gz
```

---

### 📁 6. **List Services / Ports Known by Shodan**

```bash
shodan services
```

Outputs a list of known services/ports and protocols (useful for dorking).

---

### ⚙️ 7. **Scan an IP (Using Your API Credits)**

```bash
shodan scan submit 1.2.3.4
```

This performs a scan (only available for paid accounts).

---

### 📄 8. **Account Info / API Key Info**

```bash
shodan info
```

Shows:

* Plan (Free or Paid)
* API usage
* Scan credits remaining

---

## 🧠 Bonus: Useful Shodan Search Examples

| Goal                    | Example                                      |
| ----------------------- | -------------------------------------------- |
| Find open cameras       | `port:554 has_screenshot:true`               |
| Find FTP servers        | `port:21 anonymous user`                     |
| Find default passwords  | `"default password"`                         |
| MongoDB without auth    | `product:MongoDB port:27017 -authentication` |
| Routers in Bangladesh   | `netgear country:BD`                         |
| Exposed Jenkins servers | `http.title:"Dashboard [Jenkins]"`           |

---

## ⚠️ Notes

* Free API key is limited (100 queries/month).
* Avoid scanning IPs you don’t own unless you are authorized (legal risk).
* `shodanx` is an automation layer for scripting on top of Shodan (let me know if you want examples for that too).

---

Would you like a **PDF cheat sheet** for this or want to automate these searches in a script?
