# GitHub Setup Instructions

The 11th Grade ELA curriculum has been initialized as a Git repository and is ready to be pushed to GitHub.

## To Push to GitHub

### Option 1: Using GitHub Web Interface (Easiest)

1. **Create a new repository on GitHub:**
   - Go to https://github.com/new
   - Name: `optima-11th-grade-ela` (or your preferred name)
   - Description: "Optima Academy Online: 11th Grade ELA Two-Semester Curriculum"
   - Choose: Public (so students can access if shared)
   - Click **Create repository**

2. **Add the remote and push:**
   ```bash
   cd "C:\Users\JessicaDrexel\OneDrive - OptimaEd\ELA\11th Grade ELA\11th-grade-ela"
   git remote add origin https://github.com/YOUR_USERNAME/optima-11th-grade-ela.git
   git branch -M main
   git push -u origin main
   ```
   (Replace `YOUR_USERNAME` with your GitHub username)

### Option 2: Using GitHub CLI (if installed)

```bash
cd "C:\Users\JessicaDrexel\OneDrive - OptimaEd\ELA\11th Grade ELA\11th-grade-ela"
gh repo create optima-11th-grade-ela --public --source=. --remote=origin --push
```

### Option 3: From GitHub Desktop (if installed)

1. Open GitHub Desktop
2. Click **File → Add Local Repository**
3. Browse to: `C:\Users\JessicaDrexel\OneDrive - OptimaEd\ELA\11th Grade ELA\11th-grade-ela`
4. Click **Publish repository**
5. Name it `optima-11th-grade-ela`
6. Set to Public
7. Click **Publish**

## Current Repository State

- **Location:** `C:\Users\JessicaDrexel\OneDrive - OptimaEd\ELA\11th Grade ELA\11th-grade-ela`
- **Git status:** Initialized, with 1 commit
- **Files committed:**
  - README.md
  - standards-alignment.md
  - semester-1/week-2-5-fahrenheit-451/ (3 lessons, module organizer, project assignment, VR assignment)
  - shared-resources/ (templates)

- **Ready to push:** Yes

## Next Steps After Pushing

1. **Share the repository link** with collaborators or students
2. **Continue building:** Add lessons for other modules using the same structure and templates
3. **Use GitHub for version control** as you iterate on the curriculum
4. **Create issues or milestones** to track remaining modules (Brave New World, Irving, Hamlet, etc.)

## Project Structure

```
optima-11th-grade-ela/
├── README.md                          # Course overview & setup
├── standards-alignment.md             # FL B.E.S.T. Standards mapping
├── semester-1/                        # 17 weeks
│   ├── week-1-orientation/            # [To be created]
│   ├── week-2-5-fahrenheit-451/       # ✓ Complete
│   ├── week-6-9-brave-new-world/      # [To be created]
│   └── week-10-17-short-stories/      # [To be created]
├── semester-2/                        # 19 weeks
│   ├── week-18-23-irving/             # [To be created]
│   ├── week-24-32-hamlet/             # [To be created]
│   └── week-33-36-capstones/          # [To be created]
├── shared-resources/                  # Templates & guides
│   ├── interactive-activity-templates/  # [To be created]
│   ├── assessment-rubrics/              # [To be created]
│   ├── vr-assignment-guides/            # [Fahrenheit 451 template done]
│   └── m365-integration-templates/      # [Fahrenheit 451 template done]
└── canvas-export/                     # [To be created: IMSCC files]
```

## Building Out the Full Course

The Fahrenheit 451 module serves as a **template for all other modules**. To add more units:

1. **Copy the Fahrenheit 451 folder structure** as a starting point
2. **Follow the same lesson format** (context, close reading, literary analysis)
3. **Use the same organizer and assignment templates** (modify titles/content)
4. **Create VR assignments** following the same ENGAGE-based approach
5. **Ensure all 27 Florida B.E.S.T. Standards** are distributed across units
6. **Update standards-alignment.md** as you add modules

See the Fahrenheit 451 module for detailed examples of:
- **Lesson structure** (topic, warm-up, substantive paragraph, reading, interactive activity)
- **Grammar lessons** (two per week)
- **Module organizer** (M365-integrated student workspaces)
- **Module projects** (with options, rubrics, citation guidance)
- **VR assignments** (formative, immersive, solo)

---

**Ready to complete the full two-semester course?**  
Use the existing Fahrenheit 451 modules as your template. The pedagogical framework is established; now scale it to the remaining units.
