# GMT352-Final-Project
# GMT 352 - Geographical Information Systems Final Project

## Project Title
**Geospatial Decision Support and Cadastral Conflict Management System for Agrivoltaic (Agri-PV) Site Selection in Semi-Arid Basins: A Case Study of Gölbaşı, Ankara**

---

## 1. UN Sustainable Development Goals (SDGs) Linkage
This project directly addresses **SDG 7 (Affordable and Clean Energy)** and **SDG 15 (Life on Land)**:
- **SDG 7 (Target 7.2):** Increases the share of renewable energy by identifying technically optimal solar energy zones (high solar irradiance, optimal slope/aspect, proximity to transmission lines).
- **SDG 15 (Target 15.3 & 15.5):** Prevents agricultural land degradation and protects sensitive wetland ecosystems (such as the Mogan and Eymir Lake basins) by filtering out protected natural sites and high-yield irrigated croplands before land acquisition.
- **Contribution to SDG Indicators:** The system quantifies the ratio of suitable low-productivity/marginal parcels to total agricultural land (supporting *Indicator 7.2.1* and *Indicator 15.3.1*), enabling measurable, data-driven spatial planning.

---

## 2. Problem Definition
Rapid expansion of utility-scale Solar Power Plants (GES) in central Anatolia frequently leads to spatial conflicts between energy infrastructure, prime agricultural lands, private property ownership, and ecologically sensitive basins. Traditional site selection often overlooks cadastral fragmentation, expropriation/easement costs, and micro-ecological buffer zones, causing legal delays and land degradation. This project designs a complex geospatial database and engineering workflow to evaluate parcel-level suitability by integrating topographic, climatic, environmental, and cadastral constraints.

---

## 3. Mini-World & Stakeholders (Actors)
- **Mini-World Boundaries:** The spatial scope covers the Gölbaşı district of Ankara, incorporating parcel geometries, land use/land cover (LULC) classes, Digital Elevation Models (DEM), solar radiation layers, power transmission networks, and environmental protection zones.
- **Stakeholders & System Usage:**
  1. **Geomatics & GIS Engineers:** Analyze spatial overlays, manage parcel subdivision/easement feasibility, and update spatial layers.
  2. **Energy Project Developers:** Query high-suitability parcels with minimal expropriation complexity and optimal grid proximity.
  3. **Environmental & Agricultural Authorities (e.g., Ministry of Agriculture and Forestry):** Monitor buffer zones around protected wetlands and enforce restrictions on fertile agricultural lands.
  4. **Local Landowners / Municipalities:** Access transparent zoning status and land-use classification summaries.

---

## 4. Legal and Ethical Considerations
- **Data Privacy (KVKK Compliance):** Cadastral parcel geometries and land-use attributes are modeled without exposing sensitive personal data (such as national ID numbers or private financial records of landowners); owner entities are anonymized using unique system IDs.
- **Environmental & Land Legislation:** The system enforces Turkish Soil Conservation and Land Use Law (No. 5403) and Special Environmental Protection Area (ÖÇK) regulations for the Gölbaşı basin as hard spatial constraints.
- **Open Data Licensing & Ethical AI/GIS:** Real-life elevation, satellite imagery, and solar irradiance datasets are sourced from open-access platforms (e.g., Copernicus, Global Solar Atlas) in compliance with Creative Commons / open-government licensing, ensuring unbiased and reproducible site evaluation.

---

## 5. Initial System Requirements (Requirements – I)
- **Spatial Data Storage:** The database must store vector geometries (parcels, transmission lines, protected zones) and raster-derived attributes (slope, aspect, solar irradiance).
- **Multi-Criteria Spatial Filtering:** The system must execute spatial queries (intersection, buffer, proximity, and attribute filtering) across at least five core entities (`Parcel`, `LandOwner_Anonymized`, `EnvironmentalZone`, `GridInfrastructure`, `SuitabilityAssessment`).
- **Real-Life Dataset Integration:** Incorporation of open-access Copernicus DEM / Sentinel-2 LULC data and Global Solar Atlas layers for Gölbaşı, Ankara.

---

## Schedule & Progress Tracking
- [x] **8 December (W1):** GitHub repository active, UN SDGs investigated, problem definition, legal/ethical aspects, and initial requirements (Requirements – I) completed.
- [ ] **15 December (W2):** Requirements – II, ER Diagram, and 3 UML Diagrams ready.
- [ ] **22 December (W3):** Database realization (min. 200 records/table) and SQL/Spatial queries ready.
- [ ] **27 December (Final):** Final report uploaded to HADI.
