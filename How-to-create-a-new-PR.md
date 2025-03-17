# Contributing to Our Project

We welcome contributions from new developers and seasoned contributors alike! Follow the steps below to set up your environment and submit your changes.

---

## Steps to Contribute

### 1. Fork the Repository
- Navigate to our GitHub repository:  
  [https://github.com/iClasser/iclasser-react-lms-components.git](https://github.com/iClasser/iclasser-react-lms-components.git)
- Click the **Fork** button in the top-right corner to create a personal copy of the repository under your GitHub account.

### 2. Clone Your Fork
- Clone your fork to your local machine using your fork URL. Replace `[your fork address]` with your repository URL:
  
  ```bash
  git clone [your fork address]
  ```

### 3. Add the Upstream Repository
- To keep your fork updated with the latest changes, add the original repository as an upstream remote:
  
  ```bash
  git remote add upstream https://github.com/iClasser/iclasser-react-lms-components.git
  ```

### 4. Sync with the Upstream Develop Branch (first time forked)
- Before starting work on a new feature or fix, fetch the latest changes from the upstream repository and merge them into your local `develop` branch:
  
  ```bash
  git fetch upstream
  ```

### 5. Create a New Branch
- Create a new branch for your changes. Use a descriptive branch name that reflects the purpose of your work:
  
  ```bash
  git checkout -b your-branch-name upstream/develop
  ```

fetch the latest changes from the upstream repository and merge them into your local `develop` branch:
  
  ```bash
  git fetch upstream && git pull upstream develop
  ```

### 6. Make Your Changes and Commit
- After editing or adding your code, stage your changes:
  
  ```bash
  git add .
  ```
- Commit your changes with a meaningful message:
  
  ```bash
  git commit -m "Your commit message"
  ```

### 7. Push Your Changes
- Push your branch to your fork on GitHub:
  
  ```bash
  git push -u origin your-branch-name
  ```

### 8. Create a Pull Request (PR)
- Go to your fork on GitHub, select your new branch, and click **Compare & pull request**.
- Make sure the PR is targeted against our `develop` branch.
- Provide a clear description of your changes and submit the PR.

### 9. Collaborate and Iterate
- Our community will review your PR. Be prepared to engage in discussion, make adjustments, and update your PR based on feedback.

### 10. Merge
- Once approved, your changes will be merged into the `develop` branch.

---

## Thank You!
Thank you for taking the time to contribute to our project. We appreciate your effort and look forward to your contributions. Happy coding!

If you have any questions or need assistance, feel free to open an issue or reach out on our discussion boards.