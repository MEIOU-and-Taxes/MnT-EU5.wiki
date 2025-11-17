# Git Flow Process

This repository uses a streamlined Git Flow model for mod development

## Branch Overview

### **development (default branch)**
- The main development line.
- All ongoing work is merged into this branch.
- Feature and hotfix branches originate from here.

### **feature/\***  
- Created from **dev** to implement new features or improvements.  
- Merged back into **dev** using squash merge.  
- Deleted after merge.

### **hotfix/\***  
- Created from **dev** to fix urgent issues.  
- Merged back into **dev** using squash merge.  
- Deleted after merge.

### **release**
- Created from **dev** when preparing a release.  
- Receives **only merges from dev** — no direct commits.  
- Used for release testing, documentation, and deployment steps.  
- Tagged upon release (e.g., `V1.0`).

---

# Git Flow Diagram (GitHub Wiki Compatible)
```mermaid
gitGraph
    %% Declare the development branch
    branch development
    checkout development
    commit id: "Init"
    commit id: "Initial Work"

    %% Feature Branch
    branch feature/my-feature
    commit id: "Feature Work"
    checkout development
    merge feature/my-feature id: "Feature Squashed"

    %% Release Branch (branched from development)
    branch release
    commit id: "Release Snapshot"

    %% Hotfix Branch
    branch hotfix/urgent-bug
    commit id: "Hotfix Work"

    checkout development
    merge hotfix/urgent-bug id: "Hotfix Squashed"
    checkout release
    merge hotfix/urgent-bug id: "Hotfix Squashed Release"


    %% Additional development work
    checkout development
    commit id: "More Development Work"

    %% Bring development → release for actual deployment
    checkout release
    merge development id: "Release V1.0"
    commit id: "Tag V1.0" tag: "V1.0"

---
# Git settings for following the workflow

* use rebase pull when pulling from remote (--rebase)
* use merge "No Fast Forward merge" (--no-ff)

---
# Further Notes:
Be wary and careful about the following things:
* Regularily update your feature branches to dev, the longer you wait the more merge conflict resolve work in the end!
* Never use merge rebase to update your feature branches!
* Before opening a PR ALWAYS make your feature branch up to date to dev by merging dev into your branch!
* Be VERY thoughtful and carefui with file movement and renaming between branches. It can easily cause many merge conflicts and history issues! Rename files only if really necessary!
