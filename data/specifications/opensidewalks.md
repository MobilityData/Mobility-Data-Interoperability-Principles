---
short_name: OpenSidewalks
full_name: OpenSidewalks
homepage_url: https://github.com/OpenSidewalks/OpenSidewalks-Schema
status: partially_compliant
modes: [bicycle, pedestrian_accessibility]
maintainers: [tcat-uw]
licences:
- id: CC-BY-4.0
  scopes: [specification]
licence_evidence_url: https://github.com/OpenSidewalks/OpenSidewalks-Schema/blob/main/LICENSE
first_release_year: 2023
adoption:
  lifecycle: early_adoption
  tier: early
principles:
  cost_restriction_free:
    verdict: compliant
    rationale: Licensed CC BY 4.0.
    evidence_url: https://github.com/OpenSidewalks/OpenSidewalks-Schema/blob/main/LICENSE
  publicly_documented:
    verdict: compliant
    rationale: The schema and data dictionary are published in the repository.
    evidence_url: https://github.com/OpenSidewalks/OpenSidewalks-Schema
  independent_maintainer:
    verdict: compliant
    rationale: Maintained by the Taskar Center for Accessible Technology, an academic research center at the University of Washington.
    evidence_url: https://tcat.cs.washington.edu/
  structured_releases:
    verdict: compliant
    rationale: Numbered versions and change logs in the README document.
    evidence_url: https://github.com/OpenSidewalks/OpenSidewalks-Schema#schema-versions
  open_governance:
    verdict: partially_compliant
    rationale: Public pull requests and issue tracking. The Taskar Center makes the final decisions about the schema direction and the changes in a released version.
    evidence_url: https://github.com/OpenSidewalks/OpenSidewalks-Schema
---

# Description

Open data standard for pedestrian networks. Describes sidewalks, crossings,
curbs, cycleways, and related infrastructure as a connected graph of nodes and
edges, with attributes for accessibility such as slope, presence of curb ramps,
and tactile paving. Typically serialized as GeoJSON.
