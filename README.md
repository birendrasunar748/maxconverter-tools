# MaxConverter Tools

**100% client-side, privacy-first browser converters and developer utilities.** All parsing and conversion run locally in your browser—no scan outputs, security reports, or data files are uploaded to any server.

**Website:** [https://www.maxconverter.net/](https://www.maxconverter.net/)

---

## Security & Penetration Testing Converters

### 1. Nmap XML to CSV / Excel Converter
- **Tool URL:** [https://www.maxconverter.net/p/nmap-xml-to-csv-excel-converter.html](https://www.maxconverter.net/p/nmap-xml-to-csv-excel-converter.html)
- Parse Nmap XML scan results (`-oX`) directly in the browser and export clean **CSV** or **Excel (.xlsx)** spreadsheets with host IPs, hostnames, ports, protocols, states, services, versions, and NSE script output.

#### Nmap `-oX` Usage Examples
```bash
# Standard service & version detection scan with XML output
nmap -sV -sC -oX scan_results.xml 192.168.1.0/24

# Full TCP port scan with OS detection saved as XML
nmap -p- -O -T4 -oX full_scan.xml target.example.com

# Output all formats at once (Normal, XML, and Grepable)
nmap -sV -oA network_audit 10.0.0.0/24
# Open the generated network_audit.xml file in the converter
```

### 2. Burp Suite XML to CSV / Excel Converter
- **Tool URL:** [https://www.maxconverter.net/p/burp-xml-to-csv-excel-converter.html](https://www.maxconverter.net/p/burp-xml-to-csv-excel-converter.html)
- Convert exported Burp Suite Pro / Community issue XML files and HTTP history XML exports into structured **CSV** and **Excel** tables for client reporting, triage, and vulnerability tracking.
- In Burp Suite: select issues or target items -> **Report selected issues** -> choose **XML** format -> open the exported `.xml` file locally in the converter.

---

## Developer & Community Utilities

### 3. Bulk Discord Timestamp Converter
- **Tool URL:** [https://www.maxconverter.net/p/bulk-discord-timestamp-converter.html](https://www.maxconverter.net/p/bulk-discord-timestamp-converter.html)
- Convert lists of dates/times or Unix epoch timestamps in bulk into ready-to-paste Discord dynamic timestamp tags (`<t:UNIX:F>`, `<t:UNIX:R>`, `<t:UNIX:t>`, etc.) with timezone support.

### 4. Developer Tools Suite (JSON, CSV, Base64 & More)
- **Tool URL:** [https://www.maxconverter.net/p/developer-tools.html](https://www.maxconverter.net/p/developer-tools.html)
- Browser-based utilities including:
  - **JSON ↔ CSV** conversion and formatting/validation
  - **Base64** encoding and decoding
  - Text, timestamp, and developer data transformation tools

---

## Why Client-Side?
- **Zero server uploads:** Sensitive Nmap infrastructure scans, Burp Suite vulnerability reports, and internal payloads never leave your machine.
- **Instant processing:** Powered by browser-native JavaScript and DOM/XML APIs.
- **Cross-platform:** Works on Windows, macOS, and Linux without installing Python, Ruby, or external dependencies.
