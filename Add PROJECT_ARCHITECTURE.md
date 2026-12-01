# PRALAYA AI — System Architecture

## 1. Architecture Overview

PRALAYA AI follows a modular multi-agent architecture designed to transform disaster-related data into structured assessment information and emergency response recommendations.

## 2. Input Layer

Supported or planned inputs:

- Satellite imagery
- UAV/drone images
- UAV video footage
- Geographic information
- Road network data
- Population and infrastructure datasets
- Emergency facility information

## 3. Intelligence Layer

### Vision Agent
Identifies objects and potentially affected areas from imagery.

### Damage Assessment Agent
Assesses infrastructure damage and severity.

### Geospatial Intelligence Agent
Relates detected objects and affected locations to geographic information.

### Priority Assessment Agent
Ranks affected areas based on urgency and severity.

### Response Planning Agent
Suggests emergency actions and resource requirements.

## 4. Output Layer

- Annotated disaster imagery
- Detection records
- Affected-area summaries
- Geospatial incident maps
- Priority classifications
- Emergency resource recommendations
- CSV and GeoJSON reports

## 5. Workflow

Input Data
↓
Vision Agent
↓
Damage Assessment Agent
↓
Geospatial Intelligence Agent
↓
Priority Assessment Agent
↓
Emergency Response Planning Agent
↓
Dashboard and Reports

## 6. Validation Requirements

Future implementation must validate:

- Object detection precision and recall.
- Damage classification performance.
- Georeferencing error against ground-truth coordinates.
- Road accessibility accuracy.
- Resource recommendation relevance.
- End-to-end system response time.

The target mean positional error of 10 metres must be evaluated against reference coordinates before any accuracy claim is made.

## 7. Current Prototype Scope

The published Canva website demonstrates the proposed user interface and disaster-response workflow. Model inference, live geographic data integration, and validated georeferencing are separate implementation requirements.
