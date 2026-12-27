# Task 2: Quarterly User Access Review

Ghatpath Coach Lines Pvt Ltd (fictional) · Q3 2026–27  
Prepared by Abrar Ahmed Wasi· Review date: **30 November 2026, 09:00 IST**

This repo is my Q3 user access review for a fictional coach operator. I took the HR roster and contractor list, found who had already left or whose contract had ended by 30 November 2026, then checked whether their directory or VPN accounts were still on. I listed seven leftover accounts, flagged Aarti Deshpande’s post-exit logon as the urgent case, and wrote a short IT message with what to disable and by when. 

| File | What it is |
| --- | --- |
| [findings.csv](findings.csv) | Finding table (person, system, problem, action) |
| [IT-MESSAGE.md](IT-MESSAGE.md) | Short message to the IT team |

---

## 1. What I reviewed

The company must take access away when people leave. I compared HR to two systems named in the starter brief:

- Staff directory (`directory_accounts.csv`) — enabled when `enabled = TRUE`
- Remote VPN (`vpn_accounts.csv`) — enabled when `enabled = yes`

Policy used: `policy/ACCESS-POLICY.md`.

- Access is allowed until **23:59:59 IST on the last working day** (`exit_date` or contractor `access_end`).
- A leaver is `status = Left` with an exit date on or before the review date.
- A contractor is expired only if `access_end` is **before** 30 November 2026. A contract that ends on the review date is still valid that day.

I did not log in to any live system. I only used the files in the task kit.

---

## 2. How I did the work

1. Built a current people list from `hr/hr_roster.csv`. If an `employee_id` appeared twice, I kept the row with the **latest** `join_date` (example: GCL-0060 Komal Salunkhe rejoined in 2026, so she is Active, not a leaver).
2. Parsed mixed date formats (`YYYY-MM-DD` and `DD-MM-YYYY`) before comparing them to 30 November 2026.
3. Listed leavers (`status = Left`).
4. Looked each leaver up in the directory by `employee_id`. Flagged accounts that were still enabled.
5. Matched VPN accounts by directory `username`. Flagged VPN where `enabled = yes`.
6. Listed contractors whose `access_end` was before the review date, then checked directory and VPN the same way.
7. Wrote one row per leftover account, with a required action from the policy.

Drivers and mechanics often have no directory or VPN account. That is expected and is not a finding.

---

## 3. Findings

Seven leftover accounts. One person also has activity after exit.

| Person | ID | System | Account | Problem | What to do |
| --- | --- | --- | --- | --- | --- |
| Aarti Deshpande | GCL-0181 | directory | aarti.deshpande | Left 14 Nov 2026. Account still on. Last logon 21 Nov 2026 16:41 UTC (22:11 IST), after exit. | Escalate today as possible post-exit use. Disable all accounts. Keep logs. Do not contact her. |
| Aarti Deshpande | GCL-0181 | vpn | aarti.deshpande | VPN still on (staff). | Disable today with the directory finding. Keep logs. Do not contact her. |
| Harshad Shaikh | GCL-0182 | directory | harshad.shaikh | Left 16 Oct 2026. Account still on. | Disable within 1 working day. |
| Harshad Shaikh | GCL-0182 | vpn | harshad.shaikh | VPN still on (staff). | Disable within 1 working day. |
| Madhuri Gavade | GCL-0037 | vpn | madhuri.gavade | Left 30 Sep 2026. Directory already off. VPN still on (**admin**). | Disable within 1 working day. |
| Seema Pujari | CTR-04 | directory | ext.seema.pujari | Contract ended 31 Oct 2026. Directory still on. Sponsor GCL-0154. | Disable within 1 working day and tell the sponsor. |
| Kailas Sawant | CTR-12 | vpn | ext.kailas.sawant | Contract ended 15 Nov 2026. Directory already off. VPN still on (vendor). Sponsor GCL-0188. | Disable within 1 working day and tell the sponsor. |

### Checked and not listed

- Other leavers: no enabled directory or VPN account (or they never had one).
- Anita Kamat (CTR-09): contract ended 30 Sep 2026; directory already disabled.
- Smita Hegde (CTR-07): `access_end` is 30 Nov 2026, so she is **not** expired on the review date.
- Kailas Sawant directory and Madhuri Gavade directory: already disabled.

---

## 4. Most urgent

**Aarti Deshpande (GCL-0181).**  
She left on 14 November 2026. On 30 November her directory account was still enabled, and the last logon is **after** her last allowed day. That is the only post-exit activity in this starter-scope review. IT should treat it as a possible incident today.

---

## 5. Message to IT

See [IT-MESSAGE.md](IT-MESSAGE.md). Short version: disable Aarti’s access today and keep the logs; then clear the other five leftover accounts within one working day.

---

## 6. Scope of this submission

This is the **certificate path** in `START-HERE.md` (leavers and expired contractors vs directory and VPN).

The kit also describes an optional full review (booking console, finance, role matrix, dormant accounts, unmatched accounts). That work is not in this repository.

---

## 7. How to import the table into Google Sheets

1. Create a Google Sheet titled **Task 2: Quarterly User Access Review**.
2. File → Import → Upload `findings.csv` → Replace current sheet.
3. Paste the IT message into a second tab called `IT message`, or below the table.
4. Share: **Anyone with the link → Viewer**.
5. Open the link in an incognito window to confirm it works without signing in.
