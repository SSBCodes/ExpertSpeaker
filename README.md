# ExpertSpeaker

> **For training and development of society**

Welcome to the **ExpertSpeaker** repository! This guide provides step-by-step instructions for new Windows users to install Git (including **Git Bash** and **Git GUI**), configure their Git environment, create a public GitHub repository, and clone this project locally.

---

## 📋 Table of Contents
1. [Repository Structure](#-repository-structure)
2. [Part 1: Install Git, Git Bash, and Git GUI on Windows](#part-1-install-git-git-bash-and-git-gui-on-windows)
3. [Part 2: Configure Your Git Identity](#part-2-configure-your-git-identity)
4. [Part 3: Create a Public Repository on GitHub](#part-3-create-a-public-repository-on-github)
5. [Part 4: Clone the ExpertSpeaker Repository](#part-4-clone-the-expertspeaker-repository)
   - [Option A: Using Git Bash (Command Line)](#option-a-using-git-bash-command-line)
   - [Option B: Using Git GUI (Visual Interface)](#option-b-using-git-gui-visual-interface)
6. [Part 5: Saving and Pushing Your Changes](#part-5-saving-and-pushing-your-changes)

---

## 📂 Repository Structure
* `Training_07122026/` — Training materials and session resources.
* `README.md` — Setup instructions and repository documentation.

---

## Part 1: Install Git, Git Bash, and Git GUI on Windows
The official Windows installer packages **Git Bash** (command-line tool) and **Git GUI** (visual interface) together.

1. **Download the Installer:** Visit the [Official Git for Windows Website](https://git-scm.com) and download the **64-bit Git for Windows Setup** file.
2. **Launch the Setup Wizard:** Double-click the downloaded `.exe` file and click **Yes** if Windows asks for permission to make changes.
3. **Select Components:** 
   * Click **Next** on the license screen.
   * On the **Select Components** screen, ensure that **Git Bash Here** and **Git GUI Here** are both checked under *Windows Explorer integration* so you can open them from any folder, then click **Next**.
4. **Accept Default Settings:** Click **Next** through the remaining setup screens (default editor, initial branch name, PATH environment, and HTTPS transport) to keep the recommended settings.
5. **Complete Installation:** Click **Install**, wait for the setup to finish, and click **Finish**.

---

## Part 2: Configure Your Git Identity
Before downloading or uploading code, set your name and email so Git can label your contributions accurately.

1. Click the Windows **Start** button, type `Git Bash`, and press **Enter**.
2. Set your username (replace the placeholder with your name):
   ```bash
   git config --global user.name "Your Name"
   ```
3. Set your email address (use the same email linked to your GitHub account):
   ```bash
   git config --global user.email "your_email@example.com"
   ```
4. Verify your configuration:
   ```bash
   git config --list
   ```

---

## Part 3: Create a Public Repository on GitHub
If you want to create your own public repository from scratch on [GitHub](https://github.com):

1. **Log In:** Sign in to your GitHub account (or create a free account if you are a new user).
2. **Start a New Repository:** Click the **+** icon in the top-right corner and select **New repository**.
3. **Name Your Repository:** Enter a short, descriptive **Repository name** (e.g., `ExpertSpeaker` or `my-training-project`).
4. **Add Description (Optional):** Enter a brief summary (e.g., *For training and development of society*).
5. **Select Public Visibility:** Choose the **Public** radio button so anyone can view the repository.
6. **Initialize with a README:** Check the box for **Add a README file** so the repository is immediately ready to clone.
7. **Create & Copy URL:** Click **Create repository**. Click the green **<> Code** button, ensure **HTTPS** is selected, and copy the repository link.

---

## Part 4: Clone the ExpertSpeaker Repository
Cloning downloads a local copy of `https://github.com/SSBCodes/ExpertSpeaker` onto your Windows computer. Choose **either** Git Bash or Git GUI below.

### Option A: Using Git Bash (Command Line)
1. **Open Destination Folder:** Open Windows File Explorer and go to the folder where you want to store your project (e.g., `Documents`).
2. **Launch Git Bash:** Right-click on an empty space inside the folder and select **Open Git Bash here** *(on Windows 11, click **Show more options** first)*.
3. **Run the Clone Command:** Type or paste the following command and press **Enter**:
   ```bash
   git clone https://github.com/SSBCodes/ExpertSpeaker.git
   ```
4. **Open the Project Folder:** Move into the newly downloaded folder:
   ```bash
   cd ExpertSpeaker
   ```

### Option B: Using Git GUI (Visual Interface)
1. **Launch Git GUI:** Right-click inside the folder where you want to save the project and select **Open Git GUI here** *(click **Show more options** first on Windows 11)*.
2. **Select Clone:** In the startup window, click **Clone Existing Repository**.
3. **Fill in Repository Paths:**
   * **Source Location:** `https://github.com`
   * **Target Directory:** Click **Browse**, select your destination folder, and append `/ExpertSpeaker` at the end (e.g., `C:/Users/YourName/Documents/ExpertSpeaker`).
4. **Clone:** Click the **Clone** button to download all files and open the Git GUI workspace.

---

## Part 5: Saving and Pushing Your Changes
Once you add or edit files inside your local `ExpertSpeaker` folder (such as inside `Training_07122026`), upload them back to GitHub using Git Bash:

```bash
# 1. Check which files have been added or modified
git status

# 2. Stage all changes for commit
git add .

# 3. Save a snapshot of your changes with a clear message
git commit -m "Add training notes and updates"

# 4. Upload your commits to the main branch on GitHub
git push origin main
```
*(Note: The first time you run `git push`, a browser window will pop up asking you to sign in to GitHub to authorize your Windows PC.)*
