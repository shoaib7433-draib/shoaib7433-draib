<p align="center">
  <img src="assets/banner.svg" alt="Shoaib Akhtar — Medical Engineering and Microalgae Research" width="100%">
</p>

<p align="center">
  <img src="assets/profile-photo.jpg" alt="Professional photograph of Shoaib Akhtar" width="170">
</p>

<h1 align="center">Shoaib Akhtar</h1>

<p align="center">
  <strong>Medical Engineering & Biotechnology Researcher | Microalgae, Photobioreactors & Scientific Image Analysis</strong>
</p>

<p align="center">
  <a href="mailto:shoaib413276@gmail.com"><img src="https://img.shields.io/badge/Email-shoaib413276%40gmail.com-BB001B?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://www.linkedin.com/in/shoaib-akhtar-919a373aa/"><img src="https://img.shields.io/badge/LinkedIn-Shoaib%20Akhtar-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://mertlab.org/people/shoaib-akhtar"><img src="https://img.shields.io/badge/MERT%20Lab-Research%20Profile-0B6E69?style=flat-square" alt="MERT Lab profile"></a>
</p>

## Profile

I am a Medical Engineering researcher with a multidisciplinary background in biological sciences and engineering. My master's thesis at the Asian Institute of Technology (AIT), Thailand, focuses on laboratory-scale photobioreactor design, comparative microalgal cultivation, omega-3 fatty acid composition and reproducible computational image analysis. My broader interests include bioprocess engineering, environmental biotechnology and biomedical applications.

My earlier Bachelor of Eastern Medicine and Surgery gave me a strong foundation in physiology, microbiology, biochemistry, pathology, pharmacology and clinical sciences. I am interested in interdisciplinary doctoral research connecting cultivation and bioprocess engineering with environmental biotechnology, omega 3 production, biomaterials and human health.

> **Current goal:** Funded PhD positions, exchange research placements, research assistantships and collaborations in China and internationally.

| | |
|---|---|
| **Based in** | Thailand |
| **Nationality** | Pakistani |
| **Current status** | MSc in Medical Engineering — final thesis completed; formal degree conferral expected December 2026 |
| **Primary research focus** | Microalgae cultivation,bioprocessing, photobioreactors and high value bioproducts |
| **Interdisciplinary interests** | Environmental biotechnology, biomaterials, hydrogels and biomedical engineering |

## Research interests

- Photobioreactor design, illumination control, cultivation optimisation and scale up
- Microalgal biorefineries and recovery of proteins, omega 3 fatty acids, pigments and other bioactive compounds
- Photosynthetic carbon capture, wastewater nutrient recovery and algal microbial systems
- Algal physiology, metabolic regulation and strain improvement, with an interest in molecular and synthetic biology methods
- Algae derived biomaterials, polysaccharides, hydrogels, scaffolds and biomedical applications

## Featured research

### Design and Evaluation of a Scalable Photobioreactor for Microalgal Omega-3 Production

**Master's thesis, Asian Institute of Technology | December 2026**

My final thesis compared *Chlorella vulgaris* TISTR 8580 and *Chlorella sorokiniana* TISTR 8260 over a 14-day cultivation period in a laboratory-scale photobioreactor. Both strains were cultivated separately in BG-11 medium using 1 L Erlenmeyer flasks, continuous 4000 K LED illumination and aeration, with staged expansion from 100 to 200 to 400 mL per strain.

Key contributions:

- Designed and evaluated a laboratory photobioreactor using BG 11 medium, controlled white LED illumination and aeration
- Expanded cultures in stages and monitored pH (approximately 7.0–7.7), temperature (25–28.7 °C) and visual growth
- Evaluated image-derived greenness using normalized Excess Green (ExG), fixed elliptical regions of interest, per-pixel RGB calculations and median statistics
- Examined both strains using bright field microscopy
- Characterised the three 4000 K LED bars at the cultivation plane with an Ocean Optics USB4000 fibre optic spectrometer
- Recovered and washed wet biomass by centrifugation
- Prepared samples for external fatty acid testing and interpreted the resulting FAME GC FID report within the analytical limitations
- Documented a reproducible workflow including Python scripts, ROI definitions, sensitivity analyses, numerical verification and a replay notebook
- Evaluated preliminary LED light interception, electricity use, study costs and requirements for future scale-up

<p align="center">
  <img src="assets/photobioreactor-configuration.png" alt="Laboratory photobioreactor configuration used in the thesis" width="760">
</p>

<p align="center"><em>Laboratory photobioreactor configuration used for separate cultivation of the two Chlorella strains.</em></p>

<p align="center">
  <img src="assets/microalgae-microscopy.png" alt="Bright field microscopy of Chlorella vulgaris and Chlorella sorokiniana" width="820">
</p>

<p align="center"><em>Representative bright field microscopy of cultivated C. vulgaris and C. sorokiniana.</em></p>

<p align="center">
  <img src="assets/led-emission-spectrum.png" alt="Normalised emission spectrum of the LED system" width="760">
</p>

<p align="center"><em>Normalised emission spectrum of the combined LED bars. The study evaluated spectral shape rather than absolute irradiance.</em></p>

<p align="center">
  <img src="assets/wet-biomass-comparison.png" alt="Recovered wet pellet mass for two Chlorella strains" width="700">
</p>

<p align="center"><em>Recovered wet pellet mass from 400 mL cultures: 1.05 g for C. vulgaris and 0.60 g for C. sorokiniana. These values represent wet pellet mass, not dry biomass productivity.</em></p>

### Selected experimental findings

| Measurement | *C. vulgaris* TISTR 8580 | *C. sorokiniana* TISTR 8260 |
|---|---:|---:|
| Final culture volume | 400 mL | 400 mL |
| Recovered wet pellet mass | 1.05 g | 0.60 g |
| Alpha-linolenic acid (ALA; g/100 g sample) | 0.22 | 0.44 |
| EPA and DHA | Not detected | Not detected |

*C. vulgaris* had 75% greater recovered wet pellet mass, whereas *C. sorokiniana* showed twice the reported ALA concentration. EPA and DHA were not detected at the external laboratory's detection limit of 0.01 g/100 g. These are descriptive comparisons from one cultivation unit per strain; dry biomass productivity and industrial-scale performance were not established. Protein content could not be quantified because of insufficient biomass.

### Computational image analysis and reproducibility

The thesis's Appendix E documents a normalized ExG workflow based on 14 native RGB photographs, 28 manually defined elliptical ROIs and 107,190 retained pixel records. The workflow uses Python, NumPy, pandas, Pillow and Matplotlib, with a Jupyter replay notebook.

`ExG = (2G - R - B) / (R + G + B)`

The daily index is the median of retained per-pixel values within each ROI. The workflow excludes zero denominators, records pixel counts, preserves unrounded outputs and includes sensitivity checks. ExG is an image-derived colour indicator, not a calibrated measure of biomass concentration or chlorophyll. The full thesis analysis archive is separate from the public toolkit linked below.

### Research code

- [Microalgae Research Toolkit](https://github.com/shoaib7433-draib/microalgae-research-toolkit): Python utilities for normalising LED spectra and summarising recovered wet biomass data
- [Arduino Redox Potential Meter](https://github.com/shoaib7433-draib/redox-potential-meter): documented portfolio implementation of the semester instrumentation project

## Engineering project

### Redox Potential Meter | January 2025 to May 2025

- Built an Arduino based measurement instrument
- Fabricated Ag/AgCl and platinum electrodes
- Prepared NaCl and ammonium hexachloroplatinate solutions
- Performed calibration and comparative measurements
- Integrated electrode preparation, analogue measurement and serial data reporting

## Education and training

### Master of Science in Medical Engineering

**Asian Institute of Technology, Thailand | August 2024 to December 2026**

- Completed all 48 credits, including 21 thesis credits
- Formal degree conferral expected in December 2026
- Relevant study: medical instrumentation, biological systems, characterisation methods, molecular nutrition, food toxicology and research methods

### Bachelor of Eastern Medicine and Surgery

**Government College University Faisalabad, Pakistan | September 2019 to June 2024**

- CGPA: **3.77 / 4.00** across 187 credit hours
- Foundation in anatomy, physiology, microbiology, biochemistry, pathology, pharmacology and clinical sciences

## Research experience

### Master's Thesis Researcher

**Asian Institute of Technology | Master's thesis dated December 2026**

- Designed and evaluated a laboratory photobioreactor for two *Chlorella* strains
- Prepared BG 11 culture medium and conducted staged culture expansion
- Monitored environmental conditions, performed light microscopy and evaluated image-derived greenness (ExG)
- Acquired LED spectral data with an Ocean Optics USB4000 spectrometer
- Harvested and washed wet biomass and prepared samples for external testing
- Interpreted external fatty acid results without claiming direct operation of GC FID instrumentation

### Research Assistant

**Government College University Faisalabad | July 2023 to April 2024**

- Supported phytochemical analysis, biological sample preparation and microscopy
- Contributed to literature review, data collection and scientific reporting under faculty supervision
- Organised results using Microsoft Excel and SPSS and maintained experimental records

## Laboratory, engineering and digital skills

| Area | Skills |
|---|---|
| **Biological methods** | Culture medium preparation, microalgal cultivation, microscopy, centrifugation, biomass handling, sample labelling, specimen handling and laboratory safety |
| **Measurement and instrumentation** | pH and temperature monitoring, LED spectral acquisition with Ocean Optics USB4000, electrode fabrication and calibration, interpretation of externally generated fatty acid reports and ECG fundamentals |
| **Data and research communication** | Microsoft Excel, SPSS, MATLAB, Python-based scientific analysis (NumPy, pandas, Pillow, Matplotlib), Jupyter, RGB image analysis, ROI-based measurement, reproducibility documentation, scientific writing and academic presentations |
| **Prototyping and productivity** | Arduino, Microsoft Word, PowerPoint and Canva |

<p>
  <img src="https://img.shields.io/badge/Python-Scientific%20Analysis-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/NumPy-Image%20Analysis-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/pandas-Data%20Analysis-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/Jupyter-Reproducibility-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/MATLAB-Data%20Analysis-EF6C00?style=flat-square" alt="MATLAB">
  <img src="https://img.shields.io/badge/Arduino-Prototyping-00878F?style=flat-square&logo=arduino&logoColor=white" alt="Arduino">
  <img src="https://img.shields.io/badge/SPSS-Statistics-052FAD?style=flat-square" alt="SPSS">
  <img src="https://img.shields.io/badge/Microalgae-Cultivation-2E8B57?style=flat-square" alt="Microalgae cultivation">
</p>

## Scholarships and recognition

- **His Majesty the King Scholarship**, Asian Institute of Technology, 2024 to 2026
- **Punjab Welfare Scholarship**, Government College University Faisalabad, 2019 to 2024
- **Prime Minister Youth Laptop Scheme recognition**, 2024

## Internships and clinical placements

<details>
<summary><strong>Laboratory Intern — Khidmat e Khalq Laboratories</strong> | February 2021 to June 2023</summary>

- Handled samples and supported clinical chemistry, haematology, urinalysis, semen analysis and microbiology culture workflows
- Maintained observations, equipment readiness and procedure records

</details>

<details>
<summary><strong>Pharmacy Intern — Right Medical Store</strong> | November 2020 to January 2021</summary>

- Assisted with prescription handling, supervised medication dispensing, inventory, expiry checks and patient enquiries

</details>

<details>
<summary><strong>Clinical Intern — Faisal Hospital</strong> | June 2020 to October 2020</summary>

- Assisted senior physicians with basic procedures
- Observed vital signs and supported patient records
- Gained emergency ward and surgical observation experience
- Additional undergraduate practice included a herbal pharmacy laboratory and clinical observation under a laparoscopic surgeon

</details>

## Additional professional experience

### Customer Support Executive in Medical Billing

**Ascend BPO Services, Pakistan | May 2024 to July 2024**

- Coordinated appointments and documentation among patients, healthcare providers and internal teams
- Supported prior authorisation and claim follow up

### English Teacher

**Al Qadir Public Middle School, Pakistan | August 2023 to May 2024**

- Prepared middle school lessons and assessments
- Developed presentation, mentoring and clear explanation skills

## Short courses and certifications

- **Amal Fellowship**, Amal Academy, March to May 2024: communication, public speaking, leadership, teamwork and career preparation
- **First Aid and CADRE certification**, Rescue 1122
- The Critical Role of IT Support Staff in Healthcare
- Vital Signs: Understanding What the Body Is Telling Us
- Stanford Introduction to Food and Health
- AI for Medical Diagnosis

## Conferences and volunteering

- **Best Diplomats Thailand 2025 Conference**, Bangkok, December 2025 — Project Coordinator, organising committee
- **CGIAPT Government, Academic and Industry Trialogue**, AIT Conference Center, 2025
- **MERT LAB AIT International Conference**, 2025
- **AIT Career Forum volunteer**, 2025
- **AIT Student Union volunteer**, 2025

## Languages

- **Urdu:** Native
- **English:** Professional fluency
- **Thai:** Beginner

## Academic mentorship

- **Dr. Branesh M. Pillai**, Master's thesis advisor, Asian Institute of Technology
- **Professor Dieter W. Trau**, Master's thesis coadvisor, Asian Institute of Technology

Professional contact details for academic referees are available on request.

## Collaboration

I welcome discussions with supervisors, laboratories, universities and biotechnology organisations working on:

- Microalgal cultivation and biorefineries
- Photobioreactor engineering and scale up
- Sustainable omega 3, protein and pigment production
- Photosynthesis, nutrient recovery and carbon capture
- Algae derived biomaterials, hydrogels and biomedical applications

**Contact:** [shoaib413276@gmail.com](mailto:shoaib413276@gmail.com)

<p align="center"><em>Research at the intersection of biology, engineering and sustainability.</em></p>
