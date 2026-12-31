# About

I am an independent-ish security tooling & compliance engineer.

Recently I'm working on AWS-aligned and/or APAC-focused security & compliance automation.

Here's a few of my projects.

## 🔐 AU/NZ & APAC Information Security Standards and Frameworks
  - 🇦🇺 Australia
     - ISMexplorer: AU Information Security Manual (ISM) interactive explorer tool https://ismexplorer.org
     - DitchDistance: AU vs NZ Information Security Manual(s) interactive explorer tool https://ditchdistance.org
     - Australian Energy Sector Cyber Security Framework (AESCSF) control set in OSCAL https://github.com/badenh/aescsf-oscal
  - 🇳🇿 New Zealand
     - DitchDistance: NZ vs AU Information Security Manual(s) interactive explorer tool https://ditchdistance.org
     - NZ Information Security Manual (NZISM) control set in OSCAL https://github.com/badenh/nzism-oscal
  - 🇸🇬 Singapore
    - ICT&SS Policy Reform (IM8 successor) control set in OSCAL https://github.com/badenh/sg-ictss-oscal
    - Association of Banks in Singapore's (ABS) Control Objectives and Procedures for Outsourced Service Providers (OSPAR) control set in OSCAL https://github.com/badenh/sg-ospar2.0-oscal
    - Monetary Authority of Singapore's (MAS) Technology Risk Management Guidelines (TRMG) control set in OSCAL https://github.com/badenh/sg-mas-trmg-oscal
    - CyberSecurity Agency of Singapore's Cybersecurity Code of Practice for Critical Information Infrastructure (CCoP CII) control set in OSCAL https://github.com/badenh/sg-csa-ccop-cii-oscal
  - 🇲🇾 Malaysia
    - National Cyber Security Baseline (NCSB) — Garis Asas Keselamatan Siber Negara control set in OSCAL https://github.com/badenh/my-ncsb-oscal
    - Bank Negara Malaysia (BNM) - Risk Management in Technology (RMiT) control set in OSCAL https://github.com/badenh/my-bnm-rmit-oscal/  
  - 🇹🇭 Thailand
    - NCSC Cybersecurity Standards for Cloud Systems (BE 2567/2024) - มาตรฐานความมั่นคงปลอดภัยไซเบอร์ระบบคลาวด์ของ สกมช. พ.ศ. 2567 control set in OSCAL https://github.com/badenh/th-ncsa-be2567-oscal 
  - 🇭🇰 Hong Kong
    - S17 Baseline IT Security Policy control set in OSCAL https://github.com/badenh/hk-s17-baseline-itsecpol-oscal
  - 🇯🇵 Japan
     - English translation of Japan's Common Standards for Cybersecurity Measures for Government Agencies and Related Agencies (FY2023) (政府機関等のサイバーセキュリティ 対策のための統一基準, 令和5年度版) control set in OSCAL https://github.com/badenh/jp-nco-kijyun-cmgara-fy23-oscal
     - Government of Japan Cybersecurity Policy for Critical Infrastructure Protection (March 2024 revision, English translation) in OSCAL https://github.com/badenh/jp-cpcip-2024-oscal
  - 🇰🇭 Cambodia
     - National Bank of Cambodia (NBC)'s Technology & Cyber Risk Management Guidelines (both 2019 and 2026 versions) in OSCAL https://github.com/badenh/kh-nbc-trmg-oscal
  - 🇺🇸 United States of America
    - North American Energy Reliability Corporation (NERC) Critical Infrastructure Protection (CIP) Reliability Standards in OSCAL https://github.com/badenh/nerc-cip-oscal
    - Department of Energy (DoE) / CESER Energy Sector Cloud Cybersecurity Profile (December 2026 revision) in OSCAL plus mappings to other standards https://github.com/badenh/esccp2oscal 
    
## ☁️ AWS 
- Landing Zone Accelerator (LZA)
  - LZAtracer: LZA UC vs other LZA variant comparison tool
     - https://lzatracer.net
     - :robot: CLI version (NodeJS) https://github.com/badenh/lzatracer-cli
     - :robot: packaged CLI version via npmjs https://www.npmjs.com/package/@lzatracer/cli (works offline/private repo)
  - `cfn2lza`: Converter for CloudFormation-based Landing Zones to Landing Zone Accelerator Universal Configuration stacks
    - https://github.com/badenh/cfn2lza
    - 🇹🇭 Thailand Secure Landing Zone in LZA UC https://github.com/badenh/thailand-cfn-slz-xnv-lza
    - 🇲🇾 Malaysia Secure Landing Zone in LZA UC https://github.com/badenh/malaysia-cfn-slz-xnv-lza  
  - `lzareplgen`: replacements file generator for LZA UC https://github.com/badenh/lzaucreplgen
  - `tsese2lzauc`: conversion of Trusted Secure Enclaves - Sensitive Edition (TSE-SE) to an LZA Universal Configuration industry profile https://github.com/badenh/tsese2lzauc
- AWS Region-Service Availability
  - ARSM: AWS Region-Service Matrix https://arsm.info - there's a few of these around but this was built using a specific combination of different AWS sources and to get a feed of reliable information to bootstrap other tools
   - AWS Local Zones Analysis https://gist.github.com/badenh/a86b8fba121bea8f3f0330c25dc7b610
- AWS Controls Catalog
  - AWSCtrlCatLens https://awsctrlcatlens.com/ - automatically-refreshed, machine-generated index over the AWS Control Catalog API with region, service and framework views and analytics.
- AWS Config
  - CPRB: ConfPackRuleBase https://confpackrulebase.com - analytical layer over AWS managed and custom Conformance Packs for AWS Config
  - `regsvcvalconfpack` https://github.com/badenh/regsvcvalconfpack - region-service roadtesting tool for AWS Config managed Conformance Packs
        
## 🪄 Artificial Intelligence Standards and Frameworks
- AIUC-1
  - AIUC1explorer: AIUC-1 interactive explorer tool https://aiuc1explorer.org
  - AIUC-1 in OSCAL https://github.com/badenh/aiuc1-oscal/
- NIST AI/SI RMF
  - SI RMF Initial Public Draft commentary and OSCAL https://gist.github.com/badenh/5ecb855e68e224bd11837dbba6d0a8f5 
