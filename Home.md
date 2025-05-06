# 🏥 ImageMedix (Pace University Capstone Project)

<div align="center">
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen" alt="Project Status">
</div>

> **Executive Summary**: ImageMedix is an AI-powered medical imaging system that efficiently diagnoses pneumonia and brain tumors, helping healthcare professionals make faster, more accurate decisions even in resource-constrained settings.

***

## 📋 Table of Contents
- [Project Description](#project-description)
- [Team Members](#team-members)
- [Technologies](#technologies)
- [Application Demo](#application-demo)
- [Application Manual](#application-manual)
- [Deliverables](#deliverables)
  - [Sprint Reviews](#sprint-reviews)
  - [Retrospectives](#retrospectives)
  - [Sprint Planning](#sprint-planning)
  - [Burndown Charts](#burndown-charts)
- [Project Artifacts](#project-artifacts)
  - [Architecture Diagrams](#architecture-diagrams)
  - [Product Personas](#product-personas)
  - [User Stories](#user-stories)
  - [Test Cases](#test-cases)
- [Setup Instructions](#setup-instructions)

***

## 📝 Project Description

Many healthcare facilities face challenges in diagnosing pneumonia and brain tumors quickly and accurately, often due to limited access to specialists and high workloads. Current solutions typically require separate systems to analyze different types of medical images. This leads to inefficiencies in diagnosis and delays in providing critical care. There is a need for an automated system that can efficiently classify medical images and provide preliminary diagnoses to support healthcare professionals in making timely decisions.

[Read Project Description](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/Project%20Description/Project%20Description.pdf) | [Download Project Description](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/Project%20Description/Project%20Description.docx)

***

## 👥 Team Members
<table style="width:100%" border="0" cellspacing="0" cellpadding="0">
  <tr>
    <td align="center" valign="center"><img src="https://github.com/htmw/2025S-The-Minions/raw/main/Team%20Members/Vaishnavi%20Chandrasekar.jpeg" width="250"><br />Vaishnavi Chandrasekar<br /><i>Frontend Developer</i><br />(<a href="mailto:vc69888n@pace.edu">vc69888n@pace.edu</a>)</td>
    <td align="center" valign="center"><img src="https://github.com/htmw/2025S-The-Minions/raw/main/Team%20Members/Christiana%20Heden%20Kothuru.jpeg" width="250"><br />Christiana Heden Kothuru<br /><i>Backend Developer</i><br />(<a href="mailto:ck18402n@pace.edu">ck18402n@pace.edu</a>)</td>
    <td align="center" valign="center"><img src="https://github.com/htmw/2025S-The-Minions/raw/main/Team%20Members/Deepika%20Mothkuri.jpeg" width="250"><br />Deepika Mothkuri<br /><i>ML Engineer</i><br />(<a href="mailto:dm76158n@pace.edu">dm76158n@pace.edu</a>)</td>
    <td align="center" valign="center"><img src="https://github.com/htmw/2025S-The-Minions/raw/main/Team%20Members/Greeshma%20Kenche.jpeg" width="250"><br />Greeshma Kenche<br /><i>Frontend Developer</i><br />(<a href="mailto:gk77964n@pace.edu">gk77964n@pace.edu</a>)</td>
  </tr>
  <tr>
    <td align="center" valign="center"><img src="https://github.com/htmw/2025S-The-Minions/raw/main/Team%20Members/Yucong%20Hu.jpeg" width="250"><br />Yucong Hu<br /><i>Backend Developer</i><br />(<a href="mailto:yh40346n@pace.edu">yh40346n@pace.edu</a>)</td>
    <td align="center" valign="center"><img src="https://github.com/htmw/2025S-The-Minions/raw/main/Team%20Members/Lingyi%20Luan.jpeg" width="250"><br />Lingyi Luan<br /><i>Project Manager</i><br />(<a href="mailto:ll06128n@pace.edu">ll06128n@pace.edu</a>)</td>
    <td align="center" valign="center"><img src="https://github.com/htmw/2025S-The-Minions/raw/main/Team%20Members/Yash%20Bhanubhai%20Panchani.jpeg" width="250"><br />Yash Bhanubhai Panchani<br /><i>DevOps Engineer</i><br />(<a href="mailto:yp67225n@pace.edu">yp67225n@pace.edu</a>)</td>
    <td align="center" valign="center"><img src="https://github.com/htmw/2025S-The-Minions/raw/main/Team%20Members/Rameez%20Ahmed%20Shaik.jpeg" width="250"><br />Rameez Ahmed Shaik<br /><i>ML Engineer</i><br />(<a href="mailto:rs26437n@pace.edu">rs26437n@pace.edu</a>)</td>
  </tr>
</table>

***
## Application Demo
[Watch Demo Video](https://www.youtube.com/watch?v=mApx7D96XhA) | <a id="raw-url" href="https://github.com/htmw/2025S-The-Minions/blob/main/Documents/Videos/Sprint3/Sprint3_Demo_compressed.mp4">Download Demo Video</a>

## Application Manual
### User Manual
[View User Manual](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/ImageMedix%20User%20Manual.pdf) | [Download User Manual](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/ImageMedix%20User%20Manual.docx)
### Deployment Manual
[View Deployment Manual](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/ImageMedix%20deployment%20Manual.pdf) | [Download Deployment Manual](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/ImageMedix%20deployment%20Manual.docx)
### API Documentation
[View API Documentation](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/ImageMedix%20API%20Documentation.pdf)
[Download API Documentation](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/ImageMedix%20API%20Documentation.docx)
### Technical Paper
[View Technical Paper](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/Technical%20Paper%20ImageMedix.pdf) | 
[Download Technical Paper](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/Technical%20Paper%20ImageMedix.docx)

## 🛠️ Technologies

<div style="display: flex; flex-wrap: wrap; gap: 20px; justify-content: center;">
  <div style="text-align: center; margin: 10px;">
    <h4>Frontend</h4>
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original-wordmark.svg" title="React v18.2" alt="React" width="80" height="80"/>
  </div>
  <div style="text-align: center; margin: 10px;">
    <h4>Backend</h4>
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original-wordmark.svg" title="Node.js v16.14" alt="Node.js" width="80" height="80"/>
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mongodb/mongodb-original-wordmark.svg" title="MongoDB v5.0" alt="MongoDB" width="80" height="80"/>
  </div>
  <div style="text-align: center; margin: 10px;">
    <h4>ML/AI</h4>
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original-wordmark.svg" title="Python v3.10" alt="Python" width="80" height="80"/>
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pytorch/pytorch-original-wordmark.svg" title="PyTorch v1.12" alt="PyTorch" width="80" height="80"/>
  </div>
  <div style="text-align: center; margin: 10px;">
    <h4>Deployment</h4>
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/amazonwebservices/amazonwebservices-original-wordmark.svg" title="AWS" alt="AWS" width="80" height="80"/>
  </div>
</div>

***

## 📊 Deliverables

### Sprint Reviews

#### 🎬 Sprint 0
[Watch Deliverable 0 Presentation Video](https://www.youtube.com/watch?v=Rjx-vDbo98I) | [Download Deliverable 0 Presentation Video](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/Videos/Sprint0/Sprint0_Compressed.mp4)
- [View Presentation Slides as PDF](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/PPT/Sprint%200/The%20minions%20Sprint%200.pdf)
- <a id="raw-url" href="https://github.com/htmw/2025S-The-Minions/blob/main/Documents/PPT/Sprint%200/The%20minions%20Sprint%200.pptx">Download Presentation Slides as PowerPoint</a>

#### 🎬 Sprint 1
[Watch Deliverable 1 Presentation Video](https://www.youtube.com/watch?v=U0lZxBYHUKg) | [Download Deliverable 1 Presentation Video](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/Videos/Sprint1/Presentation_Sprint1_Compressed.mp4)
- [View Presentation Slides as PDF](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/PPT/Sprint%201/The%20minions%20Sprint%201.pdf)
- <a id="raw-url" href="https://github.com/htmw/2025S-The-Minions/blob/main/Documents/PPT/Sprint%201/The%20minions%20Sprint%201.pptx">Download Presentation Slides as PowerPoint</a>
- [Watch Demo Video](https://www.youtube.com/watch?v=gvlbioCs9q8) | <a id="raw-url" href="https://github.com/htmw/2025S-The-Minions/blob/main/Documents/Videos/Sprint1/ApplicationDemo-Sprint1.mp4">Download Demo Video</a>
- [Code](https://github.com/htmw/2025S-The-Minions/tree/main/code)

#### 🎬 Sprint 2
[Watch Deliverable 2 Presentation Video](https://youtu.be/fYw0mzEZt4A?si=Y6CwBhiBMQKG9OtC) | [Download Deliverable 2 Presentation Video](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/Videos/Sprint2/Sprint2%20Presentation_compressed.mp4)
- [View Presentation Slides as PDF](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/PPT/Sprint%202/Sprint%202.pdf)
- <a id="raw-url" href="https://github.com/htmw/2025S-The-Minions/blob/main/Documents/PPT/Sprint%202/Sprint%202.pptx">Download Presentation Slides as PowerPoint</a>
- [Watch Demo Video](https://youtu.be/XPqy334Aymk?si=BgVEniugXG52hPZw) | <a id="raw-url" href="https://github.com/htmw/2025S-The-Minions/blob/main/Documents/Videos/Sprint2/Sprint2%20_Demo.mp4">Download Demo Video</a>
- [Code](https://github.com/htmw/2025S-The-Minions/tree/main/code)

#### 🎬 Sprint 3
[Watch Deliverable 3 Presentation Video](https://www.youtube.com/watch?v=ypG5oeLi-eM) | [Download Deliverable 3 Presentation Video](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/Videos/Sprint3/Sprint3_Presentation_compressed.mp4)
- [View Presentation Slides as PDF](https://github.com/htmw/2025S-The-Minions/blob/4e37f5a5b0c5c68173c9d6c97fd087b651748604/Documents/PPT/Sprint3/Sprint3_The-Minions_Presentation.pdf)
- <a id="raw-url" href="https://github.com/htmw/2025S-The-Minions/blob/4e37f5a5b0c5c68173c9d6c97fd087b651748604/Documents/PPT/Sprint3/Sprint3_The-Minions_Presentation.pptx">Download Presentation Slides as PowerPoint</a>
- [Watch Demo Video](https://www.youtube.com/watch?v=mApx7D96XhA) | <a id="raw-url" href="https://github.com/htmw/2025S-The-Minions/blob/main/Documents/Videos/Sprint3/Sprint3_Demo_compressed.mp4">Download Demo Video</a>
- [Code](https://github.com/htmw/2025S-The-Minions/tree/main/code)

### Sprint Planning

#### 📋 Sprint 3 Planning
[Watch Sprint 3 Planning Video](https://www.youtube.com/watch?v=GGCUpaiqtJ8) | [Download Sprint 3 Planning Video](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/Videos/Sprint3/Sprint3_Planning_compressed.mp4)

### Retrospectives

#### 🔄 Sprint 0 Retrospective
[Watch Sprint 0 Retrospective Video](https://www.youtube.com/watch?v=n9kPp5SZNRQ&t=21s) | [Download Sprint 0 Retrospective Video](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/Videos/Sprint0/Retrospective%20Video_Compressed.mp4)

#### 🔄 Sprint 1 Retrospective
[Watch Sprint 1 Retrospective Video](https://www.youtube.com/watch?v=vL39qxzTE6U) | [Download Sprint 1 Retrospective Video](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/Videos/Sprint1/Retro_Sprint1_Compressed.mp4)

#### 🔄 Sprint 2 Retrospective
[Watch Sprint 2 Retrospective Video](https://www.youtube.com/watch?v=HIVpfKvf12U) | [Download Sprint 2 Retrospective Video](https://github.com/htmw/2025S-The-Minions/blob/f5231822ff75b8a43cd0db98a064295ef1901b0e/Documents/Videos/Sprint2/Srpint2_Retro_compressed.mp4)

#### 🔄 Sprint 3 Retrospective
[Watch Sprint 3 Retrospective Video](https://www.youtube.com/watch?v=z5JO7AQJK4w) | [Download Sprint 3 Retrospective Video](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/Videos/Sprint3/Sprint3_Retro_compressed.mp4)

### Burndown Charts and Completed Tasks

#### 📈 Sprint 1
[Sprint 1 Completed Tasks](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/User%20Stories/Sprint%201%20Completed.pdf) | [Sprint 1 Burndown Chart](https://github.com/htmw/2025S-The-Minions/blob/main/Diagrams/Burndown%20chart%20sprint%201.png)

#### 📈 Sprint 2
[Sprint 2 Completed Tasks](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/User%20Stories/Sprint%202%20Completed.pdf) | [Sprint 2 Burndown Chart](https://github.com/htmw/2025S-The-Minions/blob/main/Diagrams/burndown%20chart%20Sprint%202.png)

#### 📈 Sprint 3
[Sprint 3 Completed Tasks](https://github.com/htmw/2025S-The-Minions/blob/main/Sprint%203%20Completed.pdf) | [Sprint 3 Burndown Chart](https://github.com/htmw/2025S-The-Minions/blob/main/burndown%20chart%203.png)

***

## 📚 Project Artifacts

### Architecture Diagrams
- [Conceptual Architecture Diagram](https://github.com/htmw/2025S-The-Minions/blob/main/Diagrams/architecture%20diagram.png)
- [Sequence Diagram](https://github.com/htmw/2025S-The-Minions/blob/main/Diagrams/sequence%20diagram.png)
- [State Diagram](https://github.com/htmw/2025S-The-Minions/blob/main/Diagrams/state%20diagram.png)

### Product Personas
- [Dr. James Patel (Radiologist)](https://github.com/htmw/2025S-The-Minions/blob/main/Persona/james%20patel.png)
- [Dr. Raj Aryan (Healthcare Director)](https://github.com/htmw/2025S-The-Minions/blob/main/Persona/raj%20aryan.png)
- [Dr. Suzen Chen (General Practitioner)](https://github.com/htmw/2025S-The-Minions/blob/main/Persona/suzen%20chen.png)

### User Stories
[View User Stories Spreadsheet as PDF](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/User%20Stories/User%20Stories.pdf) | <a id="raw-url" href="https://github.com/htmw/2025S-The-Minions/blob/main/Documents/User%20Stories/User%20Stories.xlsx">Download User Stories as Excel Workbook</a>

### Test Cases
- [Test Cases Sprint 1](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/User%20Stories/Test%20Cases%20Sprint%201.pdf) | <a id="raw-url" href="https://github.com/htmw/2025S-The-Minions/blob/main/Documents/User%20Stories/Test%20Cases%20Sprint%201.xlsx">Download as Excel</a>
- [Test Cases Sprint 2](https://github.com/htmw/2025S-The-Minions/blob/main/Documents/User%20Stories/Test%20Cases%202.pdf) | <a id="raw-url" href="https://github.com/htmw/2025S-The-Minions/blob/main/Documents/User%20Stories/Test%20Cases%202.xlsx">Download as Excel</a>
- [Test Cases Sprint 3](https://github.com/htmw/2025S-The-Minions/blob/main/Test%20Case%203%20.pdf) | <a id="raw-url" href="https://github.com/htmw/2025S-The-Minions/blob/main/Test%20Case%203.xlsx">Download as Excel</a>

***

## 🚀 Setup Instructions

### Prerequisites
- Node.js v16+
- MongoDB v4.4+
- Python 3.8+
- PyTorch 1.12+

### Local Development Setup

#### Backend Setup
```bash
# Clone the repository
git clone https://github.com/htmw/2025S-The-Minions.git
cd 2025S-The-Minions/backend

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# Edit .env with your configuration

# Start the development server
npm run dev
