---
short_name: VDV
full_name: Verband Deutscher Verkehrsunternehmen - Kernapplikation (VDV-KA)
homepage_url: https://www.eticket-deutschland.de
status: not_compliant
modes: [public_transport]
maintainers: [vdv-ets]
licences:
- id: Proprietary
  scopes: [documentation, specification]
first_release_year: 2002
adoption:
  lifecycle: active
  tier: hundred_plus
  data_producers_count: 706
  adopters_count_updated: '2026-12-16'
  data_producers_registry_url: https://www.eticket-deutschland.de/en/about-us/
  confirmed_by_maintainer: true
principles:
  cost_restriction_free:
    verdict: not_compliant
    rationale: No. Access is free for research and development after registration, but commercial use by manufacturers requires a paid subscription ((( etiKIT), ranging from €359 to €1,790/month, alongside mandatory participation/framework agreements.
    evidence_url: https://www.eticket-deutschland.de/en/about-us/
  publicly_documented:
    verdict: not_compliant
    rationale: No. High-level overviews and glossaries are public, but complete technical specifications, test tools, and XML schemas are restricted behind login walls (ASM Tool), including for free research and development access.
    evidence_url: https://www.eticket-deutschland.de/en/eticket/vdv-ka-and-eticore/
  independent_maintainer:
    verdict: not_compliant
    rationale: Industry Consortium / Sector Subsidiary. Maintained by VDV ETS, which describes itself as a nonprofit developing the standard on behalf of the German public transit industry to prevent vendor-specific solutions. It is owned and controlled by German transport associations and public transport operators under the umbrella of the VDV, so control rests with industry participants rather than an independent body.
    evidence_url: https://www.eticket-deutschland.de/en/eticket/vdv-ka-and-eticore/
  structured_releases:
    verdict: compliant
    rationale: Yes. Maintained across active releases (VDV-KA Release 1.12.1 currently live; its successor ((( etiCORE / KA 3.0.0-rc in active transition).
    evidence_url: https://www.eticket-deutschland.de/en/eticket/vdv-ka-and-eticore/
  open_governance:
    verdict: not_compliant
    rationale: Restricted. Participating transit companies and associations vote on change requests and the evolution of the standard at an annual participants' assembly, with votes weighted by usage. However, participation requires signing a participation contract, manufacturers take part through paid tiers, and access to development groups requires formal membership and contractual accession.
    evidence_url: https://www.eticket-deutschland.de/wissen/was-macht-die-teilnehmerversammlung-von-eticket-deutschland
---

# Description

National, vendor-neutral data and interface standard for electronic ticketing and electronic fare management (EFM) in German public transport, covering smart cards, 2D barcodes, mobile NFC ticketing, and background processing systems. More than 700 transit companies and associations participate in ((( eTicket Deutschland. VDV-KA is being succeeded by ((( etiCORE (KA 3.0.0).
