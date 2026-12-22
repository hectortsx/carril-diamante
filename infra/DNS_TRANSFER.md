# DNS Transfer Checklist

**Domain:** carrildiamante.com  
**Current Status:** Domain at old registrar, Route 53 hosted zone created  
**Destination:** AWS Route 53  
**Transfer Timeline:** 5-7 days + 24-48 hours DNS propagation  

---

## Current DNS Records (Captured 2026-11-19)

### MX Records (Email - Google Workspace)

| Priority | Server | Status |
|----------|--------|--------|
| 1 | aspmx.l.google.com | ✅ Active |
| 5 | alt1.aspmx.l.google.com | ✅ Active |
| 5 | alt2.aspmx.l.google.com | ✅ Active |
| 10 | alt3.aspmx.l.google.com | ✅ Active |
| 10 | alt4.aspmx.l.google.com | ✅ Active |

**Action:** Copy all 5 MX records to Route 53 ✅

### SPF Record (Email Authentication)

```
v=spf1 include:_spf.google.com ~all
```

**Location:** @ (apex)  
**Type:** TXT  
**Status:** ✅ Present  
**Action:** Copy to Route 53 ✅

### DKIM Record (Email Authentication)

**Subdomain:** google._domainkey  
**Type:** TXT  
**Value:**
```
v=DKIM1; k=rsa; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAq/qpy/2ehsk1cLuw1vaZs2EkGCpxfo4f9Nk4kqC2k8Fx178mcPBN2G7dldTYiQOsMtgxM2cj9bhmBQIGAaerFwU2CHscaS/g1eTT4CEq3wKykEKpDR9/ImRzrvSyRKZZXPD3SdKhVFZ L0mxpuHN1kD8IrAqKOMq79LmRa+3Ud3r5asTujBqk5wKArU0W7ed+vR/kvWfU/PVHTBRiGPLF71i1IEJQIzXYOIiliA6PTGHsFYGoXVnswWv7tVpSgEWzoaKb1skjnylo6/c/BDA29YtaCsGFagmj1Yyc5TND/P1IbqKGcjhTIywVDsnwVdozbXm0DDTADszqx6Y9Z8uo bQIDAQAB
```

**Status:** ✅ Present  
**Action:** Copy to Route 53 ✅

### DMARC Record (Email Policy - NEW)

**Subdomain:** _dmarc  
**Type:** TXT  
**Value:**
```
v=DMARC1; p=none; rua=mailto:admin@carrildiamante.com
```

**Status:** ⚠️ Missing (currently not present)  
**Action:** Add to Route 53 (security best practice) ✅

---

## Route 53 Records to Add (Before Transfer)

### Step 1: Email Records (MX, SPF, DKIM, DMARC)

**Route 53 Hosted Zone:** Z0777108324GTH2Y1VTG0

Add these records in Route 53 console:

#### MX Records
```
Name: carrildiamante.com
Type: MX
Values:
  1 aspmx.l.google.com
  5 alt1.aspmx.l.google.com
  5 alt2.aspmx.l.google.com
  10 alt3.aspmx.l.google.com
  10 alt4.aspmx.l.google.com
TTL: 300
```

#### SPF Record
```
Name: carrildiamante.com
Type: TXT
Value: "v=spf1 include:_spf.google.com ~all"
TTL: 300
```

#### DKIM Record
```
Name: google._domainkey.carrildiamante.com
Type: TXT
Value: "v=DKIM1; k=rsa; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAq/qpy/2ehsk1cLuw1vaZs2EkGCpxfo4f9Nk4kqC2k8Fx178mcPBN2G7dldTYiQOsMtgxM2cj9bhmBQIGAaerFwU2CHscaS/g1eTT4CEq3wKykEKpDR9/ImRzrvSyRKZZXPD3SdKhVFZ L0mxpuHN1kD8IrAqKOMq79LmRa+3Ud3r5asTujBqk5wKArU0W7ed+vR/kvWfU/PVHTBRiGPLF71i1IEJQIzXYOIiliA6PTGHsFYGoXVnswWv7tVpSgEWzoaKb1skjnylo6/c/BDA29YtaCsGFagmj1Yyc5TND/P1IbqKGcjhTIywVDsnwVdozbXm0DDTADszqx6Y9Z8uo bQIDAQAB"
TTL: 300
```

#### DMARC Record (New)
```
Name: _dmarc.carrildiamante.com
Type: TXT
Value: "v=DMARC1; p=none; rua=mailto:admin@carrildiamante.com"
TTL: 300
```

### Step 2: Website Records (after CloudFront created)

After Phase 3 (CloudFront distribution), add:

```
Name: carrildiamante.com
Type: A (Alias)
Target: CloudFront distribution domain
TTL: 300

Name: www.carrildiamante.com
Type: A (Alias)
Target: CloudFront distribution domain
TTL: 300
```

### Step 3: ACM Validation Record (Already added)

```
Name: _6b1d0213b940ac99a3b745ece048f383.carrildiamante.com
Type: CNAME
Value: _d3ca6c1147bf2fe19624362371b4a863.wzccmgtwzk.acm-validations.aws
TTL: 300
```

**Status:** ✅ Already added for certificate validation

---

## Domain Transfer Steps

### Pre-Transfer Checklist

- [ ] Current registrar identified: _______________
- [ ] Auth code obtained from current registrar
- [ ] Domain unlocked at current registrar
- [ ] All email records added to Route 53 (MX, SPF, DKIM, DMARC)
- [ ] ACM certificate validated (shows "Issued")

### Transfer Process

1. **Go to Route 53 Console:**
   - https://console.aws.amazon.com/route53/

2. **Start Domain Transfer:**
   - Domains → Registered domains → Transfer domain
   - Enter: carrildiamante.com
   - Click "Check"

3. **Enter Auth Code:**
   - Paste auth code from current registrar

4. **Select Duration:**
   - 1 year (auto-renews)

5. **Complete Purchase:**
   - Confirm and pay ($12/year)

6. **Authorize Transfer:**
   - Email confirmation from current registrar
   - Click authorize link (takes 1-7 days)

### Post-Transfer

- [ ] Domain shows in Route 53 "Registered domains"
- [ ] Nameservers auto-updated to Route 53
- [ ] Email delivery working (MX records active)
- [ ] Website DNS resolves (after CloudFront added)
- [ ] SSL certificate validated

---

## Timeline

| Phase | Timeline | Status |
|-------|----------|--------|
| Email records added to Route 53 | Now | ⏳ Pending |
| ACM certificate issued | 5-15 min | ⏳ Pending |
| Domain transfer requested | Now | ⏳ Pending |
| Domain authorization email | 1 day | ⏳ Pending |
| Domain transfer complete | 1-7 days | ⏳ Pending |
| DNS propagation complete | 24-48 hours after | ⏳ Pending |
| **Email fully working** | 2-7 days | ⏳ Pending |
| **Website live on CloudFront** | After Phase 3 | ⏳ Pending |

---

## Registrar Details

**Current Registrar:** Squarespace Domains II LLC  
**Registrar IANA ID:** 895  
**Domain Status:** Active  
**Domain Created:** 2023-03-01  
**Domain Expires:** 2028-03-01  
**Current Nameservers:** Google Domains  
  - ns-cloud-e1.googledomains.com
  - ns-cloud-e2.googledomains.com
  - ns-cloud-e3.googledomains.com
  - ns-cloud-e4.googledomains.com

**Domain Lock Status:** ✅ Unlocked (2026-11-19)  
**Auth Code:** ⏳ Waiting for email from Squarespace  
**Registrar URL:** https://domains2.squarespace.com  

---

## Important Notes

### Email Safety

- MX records copied to Route 53 BEFORE transfer
- SPF, DKIM records copied to Route 53 BEFORE transfer
- DMARC policy added for security
- Email will NOT be interrupted during transfer

### DNS Propagation

- Global DNS propagation takes 24-48 hours
- Some providers may cache for longer
- Check status: `dig carrildiamante.com +short`

### Rollback Plan

If anything goes wrong:
1. Can return to old registrar (within 60 days of transfer)
2. Email records already in Route 53, so no data loss
3. Keep old registrar login credentials

---

## Transfer Progress

### Phase: Auth Code & Email Records

- [x] Email records documented from current DNS
- [ ] Email records added to Route 53 (MX, SPF, DKIM, DMARC)
- [x] Domain unlocked at Squarespace
- [x] Auth code requested from Squarespace
- [ ] Auth code received (⏳ WAITING FOR EMAIL)
- [ ] Start transfer in Route 53

### Once Auth Code Arrives

1. Check inbox for email from Squarespace with auth code
2. Subject should contain "Authorization Code" or "Transfer Code"
3. Copy the auth code
4. Ready to proceed with Route 53 transfer

### Next Steps (In Order)

1. ✅ Email records documented
2. ⏳ **Add email records to Route 53** (5 MX + SPF + DKIM + DMARC)
3. ⏳ **Wait for Squarespace auth code email**
4. ⏳ Start domain transfer in Route 53 (with auth code)
5. ⏳ Authorize transfer via email from Squarespace
6. ⏳ Wait for transfer completion (1-7 days)
7. ⏳ Verify nameservers changed to Route 53
8. ⏳ Create CloudFront distribution (Phase 3)
9. ⏳ Add website A/AAAA records to Route 53
10. ⏳ Verify website live

---

## Current Status

**Date:** 2026-11-19  
**Domain Status:** Unlocked, auth code requested  
**Transfer Status:** Waiting for authorization code email from Squarespace  
**Email Records Status:** Ready to add to Route 53  
**Next Action:** ⏳ Check email for auth code

---

**Last Updated:** 2026-11-19  
**Updated By:** Claude  
**Status:** Awaiting Squarespace auth code email
