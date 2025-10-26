# Design Process Overview

**Team:** Deco May Cry  
**Project:** TagIt! — Interactive, location-based public electronic graffiti system  

---

## 🎯 1. Summary & Links
- 🎨 **Prototype:** [http://47.121.140.22:3000/](http://47.121.140.22:3000/)  
- 🖼️ **Poster (A2 PDF):** [Poster.pdf](../blob/main/PROJECT_PLAN/Presentation/poster.pdf)  
- 📘 **Brochure:** [Brochure.pdf](../blob/main/PROJECT_PLAN/Presentation/Brochure.pdf)  
- 📄 **README:** [Repository README](../blob/main/README.md)

> **Goal:** Reimagine graffiti as a *legal, social, and inclusive* creative practice that encourages citizens to engage in shared public art through digital collaboration.

---

## 🔍 2. Research & Key Insights
**Methods:**  
- 5 semi-structured interviews with artists and students  
- Secondary research on digital graffiti and public interaction  
- System analysis of collaboration and awareness (Weiser, 1991; Hallnäs & Redström, 2001)

**Findings:**  
- Graffiti as **communication** and **identity** within the community.  
- Users want a **safe and open** space to express themselves.  
- **Instant feedback** (likes, comments) builds motivation.  
- **Collaboration** encourages creativity and dialogue.  
- Preference for **temporary visibility**—art that fades naturally.

**Design Implications:**  
1. Simple guest access (no login)  
2. Real-time projection for co-presence  
3. Multi-user co-drawing  
4. Feedback layer (likes & merge)  
5. Gradual fading to reflect impermanence

---

## 🎨 3. Design Iteration
**Low-fidelity phase:**  
- Storyboards and sketches designed with tablet and paper.  
- Key flow: *Scan → Draw → Publish → Project to wall*.

**High-fidelity phase:**  
- Figma prototype developed collaboratively.  
- Features include:  
  - Multiple brush styles  
  - Color palette & eraser  
  - Undo/redo  
  - Preview before publish  
  - Live projection demo  

**Technical prototype:**  
- Front-end: HTML / JavaScript  
- Back-end: Node.js / Express  
- Database: lightweight JSON store for user drawings  

---

## 🧪 4. User Evaluation
**Testing method:** Task-based user tests with pairs of users.  

**Scenario tasks:**  
1. Draw together on the same wall.  
2. Post graffiti to the community board.  
3. Like and comment on others’ works.  

**Observed behavior:**  
- Participants felt excitement seeing their graffiti projected.  
- Needed clearer entry to collaboration mode.  
- Brushes and undo were highly requested.  
- Some UI buttons overlapped on mobile.

**Pain points:**  
- Network latency during collaboration  
- Difficult gesture control  
- Missing undo function  
- Long titles obscured delete buttons  

**Improvements planned:**  
- Add undo/redo  
- Optimize sync latency  
- Improve UI layout and icons  
- Enhance brush smoothness  

---

## 🧩 5. Final Prototype
Below are screenshots from our high-fidelity system.

![Interface Overview](https://github.com/user-attachments/assets/a7d53ee1-e0c8-4903-b5ff-723f75c9112c)
![Drawing Tools](https://github.com/user-attachments/assets/2e63b285-b4ce-43bb-93c6-ada679f9c872)
![Collaboration](https://github.com/user-attachments/assets/3a1cfbc1-b96c-404b-949c-d3dbd5114150)
![Gallery](https://github.com/user-attachments/assets/16dad3dc-c811-4a72-821c-70dc077e6fb3)

---

## 👥 6. Team Contributions
| Member | Role | Key Contributions |
|:---|:---|:---|
| **Chen Li** | Project coordination & documentation | Integrated front-end code, compiled reports, tested system |
| Shino Peng | UI/UX design | Designed high-fidelity Figma and UI flow |
| Yuhang Wu | Front-end developer | Implemented drawing board & collaboration logic |
| Hok Leung Lee | Back-end developer | Built data exchange & storage system |
| Haoran Liang (Eden) | Research & writing | Conducted interviews, synthesized ethical principles |

---

## 💭 7. Reflection
The biggest challenge was balancing *open expression* with *moderation*.  
Through iterative testing, we found that visibility and collaboration can foster creativity only when users feel safe and respected.  
Our next step is to improve **real-time synchronisation** and **interaction clarity** for smoother multi-user experience.

---

## 📚 8. References
- Weiser, M. (1991). *The Computer for the 21st Century.*  
- Hallnäs, L., & Redström, J. (2001). *Slow Technology: Designing for Reflection.*  
- Loke, L., & Matthews, B. (2020). *Ethics for Interaction Design.*  
- Striner, A. et al. (2022). *Co-creation Ethics in Design Research.*  