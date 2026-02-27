# Skilled Based Assessment (SBA) 1 – Git & GitHub Fundamentals

## Project Description

This project was completed as part of my first Skilled Based Assessment (SBA) at Per Scholas. The purpose of this assessment was to practice core Git and GitHub concepts, including repository creation, cloning, branching, staging, committing, merging, and resolving merge conflicts.

Using a simple HTML webpage, I implemented header and footer features while following proper Git workflows and version control practices.

---

## Learning Objectives

This project focused on reinforcing the following skills:

* Creating a GitHub repository
* Cloning a repository to a local machine
* Creating and switching between branches
* Staging and committing changes
* Merging branches into the main branch
* Resolving merge conflicts
* Pushing updates to GitHub

---

## Features Added

### Header Feature

* Created a `feature/header` branch
* Added a header section to the webpage
* Staged and committed the changes

### Footer Feature

* Created a `feature/footer` branch
* Added a footer section to the webpage
* Staged and committed the changes

### Merge Conflict Practice

* Returned to the `feature/header` branch
* Added an additional footer to intentionally create a merge conflict
* Attempted to merge branches into `main`
* Identified and resolved the merge conflict
* Successfully merged all changes

### Final Integration

* Pushed the completed project to GitHub after resolving conflicts

---

## Technologies Used

* HTML5
* Git
* GitHub
* Visual Studio Code
* Git Bash (VS Code integrated terminal)

---

## Git Workflow Used

The following Git commands were practiced during this project:

```bash
git clone <repository-url>
git branch feature/header
git checkout feature/header
git add .
git commit -m "Added header feature"

git branch feature/footer
git checkout feature/footer
git add .
git commit -m "Added footer feature"

git checkout main
git merge feature/header
git merge feature/footer

git push origin main
```

---

## Project Structure

```
project-folder/
│
├── index.html
└── README.md
```

---

## Key Takeaways

This assessment helped strengthen my understanding of:

* Git branching strategy
* Version control best practices
* Merge conflict resolution
* Safe integration of new features
* Real-world developer workflow

Although I am still building proficiency, this project significantly improved my confidence using Git and GitHub.

---

## Author

**Fabiola Aurelien**
Per Scholas – Software Engineering Student

---

## Program Information

This project was completed during Week 1 of the Per Scholas Software Engineering program as part of the Skilled Based Assessment (SBA) series.

---

## Future Improvements

Planned enhancements include:

* Adding CSS styling
* Improving webpage layout
* Practicing pull requests and collaboration workflows
* Expanding Git workflow knowledge
