# Meeting Notes

## Table of Contents

- [Sept 23 - 3:00 PM](#sept-23---300-pm)
- [October 21 - 3:00 PM](#october-21---300-pm)

---

## Sept 23 - 3:00 PM

### Attendance

- Faye Mao
- Sid
- Yuting
- Devan

### Areas of Interest for Research

**Ethics and Technology**
- Alice Huang - chuan364@uwo.ca

**Bioinformatics**
- Elvis C.S. Chen - echen29@uwo.ca
- Boyu Wang - bwang@csd.uwo.ca
- Joern Diedrichsen - jdiedric@uwo.ca

**Data / Machine Learning**
- Katarina Grolinger - kgroling@uwo.ca

**Finance + Machine Learning**
- Cristian Bravo Roman - cbravoro@uwo.ca

**Artificial Intelligence**
- *Prediction Markets*
  - Aleksander Essex - aessex@uwo.ca

**Computer Vision, Knowledge Translation**
- Pooja Viswanathan - pviswana@uwo.ca

**London Traffic Jam & Urban Planning**
- Jinhyung Lee - jinhyung.lee@uwo.ca
  - Has a paper that asks AIs if they can identify a city's "place identity"

### Template Email

```text
Dear Professor _____,

My name is Tsidkenu Tomori, and I am reaching out on behalf of my group, which includes Yuting Hou, Faye Mao, and Devan Sodhi. We are students in 4470Y: Software Maintenance and Configuration Management and are currently in the process of finding a supervisor for our capstone project.

We are interested in your work in ______________, and we were wondering if you would be open to supervising our group throughout the full school year, as we work on ___________. We are also open to any project ideas you may have that relate to this topic.

If you are unable to supervise us, we would also greatly appreciate if you could point us to any professors whose research interests could align with ours.

Thank you for your time and consideration. We look forward to hearing back from you!

Best,
Tsidkenu Tomori
Yuting Hou
Faye Mao
Devan Sodhi
```

### Proposed Tech Stack

**App (Frontend)**
- Figma (for designing)
- JSX + React Native + Expo (for building)

**App (Backend)**
- Golang

**Database(s)**
- PostgreSQL (main storage)
- Redis (cache/queue)
- Goose (extremely optional, but useful for DB migrations; since our schema is probably set before we start building, we can likely skip it)

**Logging**
- PostHog (product logs)
- Zerolog or Zap (backend logs)
- Loki (log storage)
- Prometheus (metrics)
- Grafana (dashboard)
- OTel (traces)

> ^ might be over-engineered ngl

### Things to Think About

- **Auth** - provider, library, integration, JWT?
- **ML models** - real-time flagging based on behaviour?
- **Computer vision** - OCR for student cards? Face scans?
- **Auto room mapping** - would be nice to have a universal way to map rooms, though ambitious without manually setting rooms

---

## October 21 - 3:00 PM

### Attendance

- Faye Mao
- Sid
- Yuting
- Devan

### Tasks

| Task | Owner |
| --- | --- |
| List of specs | Faye |
| Gantt chart with assignments | Sid |
| ER diagram draft | Yuting |
| Technology we plan to use and rationale behind it | Devan |
| Screenshots of layout *(optional)* | Unassigned |

### Links

- [Shared Google Doc](https://docs.google.com/document/d/1asHq9mM0EVV2TY5JdwxjKDB3FEpi1Gm9GLjHabejPKw/edit?usp=sharing)