# Canada Cold Chain Exposure Dataset (November 2026)

Public aggregate dataset, methodology, and responsible disclosure summary for the **Canada Cold Chain Exposure Report** published by [cybrxprt](https://www.cybrxprt.com/cold-chain) (the cybersecurity subsidiary of [247Techify](https://www.247techify.com)).

- **Interactive Report:** https://www.cybrxprt.com/cold-chain
- **Downloadable PDF Brief:** https://www.cybrxprt.com/reports/canada-cold-chain-exposure-report.pdf
- **Live JSON Endpoint:** https://www.cybrxprt.com/data/canada-cold-chain.json
- **Check Your Own Perimeter Passively:** https://www.cybrxprt.com/tools/exposure-check

---

## Executive Summary (`2026-11-25`)

Following the October and November 2026 European supermarket and cold-storage refrigeration cyberattacks (`CERTFR-2026-ALE-012`), cybrxprt measured passive internet exposure across refrigeration controller fingerprints in Canada using Shodan.

| Metric | Observed Value |
| :--- | :--- |
| **Exposed Canadian Services** | **1,079** |
| **Unique Canadian Public IPs** | **104** |
| **End-of-Life (EOL) Models** | **825 (76.5%)** |
| **Cellular or Residential Links** | **2.9%** (`31` services) |
| **Data Collection Date** | `2026-11-25` |
| **Source** | Passive Shodan telemetry |

### Breakdown by Vendor & Model

| Vendor | Exposed Services | Primary Product Fingerprint |
| :--- | :---: | :--- |
| **Dixell** | 825 | Dixell XWEB (legacy generations, EOL) |
| **Danfoss** | 132 | Danfoss AK-SM 800 / 800A / 720 (StoreView) |
| **Copeland** | 117 | Copeland Site Supervisor |
| **CAREL** | 5 | CAREL pCOWeb |

### Breakdown by Canadian Province

| Province / Grouping | Exposed Services |
| :--- | :---: |
| **Quebec** | 869 |
| **Ontario** | 115 |
| **Saskatchewan** | 48 |
| **Alberta** | 24 |
| **Manitoba** | 11 |
| **British Columbia** | 8 |
| **New Brunswick** | 3 |
| **Other provinces/territories (each <3)** | 1 |

See the complete aggregate JSON dataset in [`data/summary.json`](./data/summary.json).

---

## Strictly Passive Methodology & Responsible Disclosure

1. **Zero Active Probing:** cybrxprt sent zero packets, login attempts, or HTTP requests to any refrigeration controller. All counts come from passive index snapshots and deterministic classifier rules filtering out 4 false-positive raw rows.
2. **Zero Device Identifiers Published:** No IP addresses, hostnames, banner payloads, ASN owners, or grocery/logistics operator names are stored or published in this repository. Small provincial counts (`< 3`) are bucketed to protect operator anonymity.
3. **Coordinated Notification:** Anonymized technical findings are shared privately with relevant sector responders and facility operators seeking remediation.

---

## Five-Step Remediation Action Plan

1. **Remove Direct Internet Exposure:** Take StoreView, XWEB, Site Supervisor, and pCOWeb web consoles off public IPv4 addresses immediately.
2. **Isolate Behind an OT DMZ + MFA VPN / ZTNA:** Segment refrigeration controllers into an internal OT VLAN separated from corporate and store Wi-Fi per Purdue Level 3 patterns.
3. **Verify Patch & Firmware Lifecycle:** Replace end-of-life controllers (`76.5%` of observed Canadian exposure) or enforce strict compensating firewall isolation where hardware replacement takes longer.
4. **Rotate Default Credentials & Disable Plaintext HTTP:** Replace factory passwords, close unencrypted HTTP ports (`80`, `8080`) where exposed, and require jump-host authentication.
5. **Monitor External IPs Passively:** Check branch office, plant, and cold-storage public IPs regularly using cybrxprt's free passive [External Exposure & Open Port Checker](https://www.cybrxprt.com/tools/exposure-check).

---

## Citation

If you reference these numbers in security briefings, trade journalism, or academic work, please cite:

```bibtex
@techreport{cybrxprt2026coldchain,
  author       = {{cybrxprt}},
  title        = {Canada Cold Chain Exposure Report (November 2026 Edition)},
  institution  = {cybrxprt (247Techify)},
  year         = {2026},
  month        = {11},
  url          = {https://www.cybrxprt.com/cold-chain}
}
```

## License

This aggregate dataset and documentation are licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. See [`LICENSE`](./LICENSE).
