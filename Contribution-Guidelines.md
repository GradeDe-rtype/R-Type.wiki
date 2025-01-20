Welcome to the **R-Type Project Contribution Guide**! Thank you for your interest in contributing to our project.
Collaborative contributions are what make open-source projects thrive, and we appreciate every effort to improve R-Type, whether it's bug reports, feature suggestions, documentation improvements, or code contributions.  

<br>

---

<br>

# How to Contribute

## Step 1: Fork the Repository  
1. Go to the **[R-Type Repository](https://github.com/GradeDe-rtype/R-Type)**.  
2. Click the **"Fork"** button to create a personal copy of the repository.  
3. Clone your forked repository to your local machine:  
   ```bash
   git clone https://github.com/your-username/R-Type.git
   cd R-Type
   ```

## Step 2: Create a Branch  
Create a new branch based on the changes you're planning to make:  
- **For Features:** `feature/your-feature-name`  
- **For Bug Fixes:** `fix/your-bug-name`  
- **For Documentation:** `docs/your-doc-change`  

```bash
git checkout -b feature/new-cool-feature
```

## Step 3: Make Your Changes
- Follow the **[Code Conventions](https://github.com/GradeDe-rtype/R-Type/wiki/Code-Conventions)**.  
- Test your changes thoroughly.  
- Ensure your code builds without errors. 
- Run the pre-commit script before committing:  
  ```bash
  ./bin/pre-commit
  ``` 
- Unit tests can be runned with the run_tests script:
   ```bash
  ./bin/run_tests.sh
  ``` 

## Step 4: Commit Your Changes
Write clear, descriptive commit messages:  
```bash
git add .
git commit -m "[+] feat: Added new multiplayer matchmaking feature"
```

Follow the commit message conventions:  
- **[+] `<DESCRIPTION>`:** Add a new feature  
- **[~] `<DESCRIPTION>`:** For updates/fixes.  
- **[-] `<DESCRIPTION>`:** For deletions.  

## Step 5: Push Your Changes
Push your changes to your fork:  
```bash
git push origin feature/new-cool-feature
```

## Step 6: Open a Pull Request  
1. Go to the **main repository** on GitHub.  
2. Click on **"Pull Requests"** > **"New Pull Request"**.  
3. Select your branch and submit your PR with a clear description.  

<br>

---

<br>

# Code of Conduct
- Be respectful to other contributors.  
- Communicate clearly and avoid offensive language.  
- Collaborate and help resolve conflicts constructively.  

<br>

---

<br>

# Labels and Workflow

We use **GitHub Labels** to categorize contributions:  

| **Label**        | **Description**                     |
|-------------------|-------------------------------------|
| 🟣 **design**     | UI/UX improvements or redesigns     |
| 🔵 **devops**     | Changes in CI/CD workflows          |
| ⚪ **documentation** | Improvements in documentation       |
| 🔵 **enhancement**   | Enhancement of existing functionality          |
| 🟢 **feature**    | New features or requests            |
| 🟡 **fix**        | Bug fixes or issue resolutions      |
| 🔴 **maintenance**| Dependency updates or code cleanup |
| 🟤 **investigation** | Research or exploration tasks       |
| 🟢 **testing**    | Unit, integration, or end-to-end tests |

Make sure your PR is appropriately labeled to help reviewers.  

<br>

---

<br>

# Best Practices

- **Write Clean Code:** Follow the **[Code Conventions](https://github.com/GradeDe-rtype/R-Type/wiki/Code-Conventions)**.  
- **Small, Focused Changes:** Keep PRs small and focused on a single task.  
- **Documentation:** Update relevant documentation with your changes.  
- **Tests:** Ensure your changes have appropriate tests (unit, integration, etc.).  

<br>

---

<br>

# Reporting Issues
If you encounter a bug, have a feature request, or see a documentation error:  
1. Check the **existing issues** to avoid duplicates.  
2. Open a new issue with:  
   - **Clear title**  
   - **Detailed description**  
   - **Steps to reproduce (if applicable)**  
3. Use appropriate labels (`fix`, `enhancement`, `documentation`).  

<br>

---

<br>

# Communication
- Discuss larger changes in a **GitHub Issue** before starting work.  
- Use clear and respectful communication in PRs and issue threads.  
- If you're unsure about something, don't hesitate to ask!  

<br>

---

<br>

# Need Help?
- Check the **[Project Wiki](https://github.com/GradeDe-rtype/R-Type/wiki)** for additional documentation.  
- Open an issue with the **`investigation`** label if you're exploring something new.  
- Reach out to maintainers directly via GitHub discussions.  

<br>

---

<br>

Thank you for contributing to **R-Type**! Every contribution, big or small, is valued and appreciated.  

**Let's build something great together! 🚀**  