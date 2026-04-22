# wb9
Clone a GitHub repository, modify a file and push the changes back to the repository.

git clone https://github.com/<username>/<repo-name>.git
cd <repo-name>

echo "Updated content" >> README.md
cat README.md
git diff

git add README.md
git commit -m "docs: update README with new content"
git push origin main
git log --oneline -3



---

## **Aim**

To clone an existing GitHub repository, modify a file in the local repository, and push the updated changes back to the remote GitHub repository using Git commands.

---

## **Procedure**

### **Step 1: Clone the Repository**

* Use the `git clone` command to copy the remote repository to the local system.

```bash
git clone https://github.com/<username>/<repo-name>.git
cd <repo-name>
```

* This creates a local copy of the repository and moves into its folder.

---

### **Step 2: Modify a File**

* Add or update content in an existing file (example: README.md).

```bash
echo "Updated content" >> README.md
```

* View the updated file content:

```bash
cat README.md
```

* Check what changes were made:

```bash
git diff
```

---

### **Step 3: Stage, Commit, and Push Changes**

* Add the modified file to staging area:

```bash
git add README.md
```

* Commit the changes with a message:

```bash
git commit -m "docs: update README with new content"
```

* Push the changes to the remote repository:

```bash
git push origin main
```

---

### **Step 4: Verify Commit History**

* View recent commits:

```bash
git log --oneline -3
```

---

## **Result**

The GitHub repository was successfully cloned to the local system, a file was modified, and the changes were committed and pushed back to the remote repository. The updates were verified using Git commit history.
