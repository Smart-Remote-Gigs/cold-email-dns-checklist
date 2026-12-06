# B2B Cold Email DNS & Deliverability Checklist

A clean, pre-flight infrastructure checklist for freelancers and outbound operators setting up secondary outreach domains.

## 1. Domain Isolation
- [ ] Purchase 1 to 2 secondary domains separate from your primary brand domain.
- [ ] Configure 301 redirect from the secondary domain root to your main portfolio or agency site.
- [ ] Limit sending capacity to 30 to 40 outbound emails per inbox daily after warmup.

## 2. Core DNS Authentication Records
- [ ] **SPF Record:** Authorized sending IPs configured with a strict `~all` or `-all` mechanism (avoid multiple SPF records on one domain).
- [ ] **DKIM Record:** 2048-bit cryptographic key enabled inside Google Workspace or Microsoft 365 and verified via DNS lookup.
- [ ] **DMARC Record:** Published at `_dmarc.yourdomain.com` starting with `p=none` during monitoring, moving to `p=quarantine` once alignment passes.
- [ ] **Custom Tracking Domain:** CNAME record configured for open/click tracking (or disable link tracking completely for plain-text deliverability).

## 3. Pre-Launch Warmup
- [ ] Run automated peer-to-peer warmup across rotated inboxes before launching live campaigns.
- [ ] Audit subject lines for spam trigger formatting before sending.

---

### Full Operational Guides & Interactive Utilities
- Complete Technical Guide: [Freelance Cold Emailing Infrastructure Guide](https://smartremotegigs.com/freelance-cold-emailing-guide/)
- Free Browser Tools: [Smart Remote Gigs Free Utilities](https://smartremotegigs.com/tools/)
