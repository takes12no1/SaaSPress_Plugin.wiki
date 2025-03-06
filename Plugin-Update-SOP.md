#### Title: Updating the "SaaSPress" WordPress Plugin hosted on GitHub

**Overview**  
This guide outlines the steps to update "SaaSPress" (versioned as a WordPress plugin) on GitHub, including version control, tagging, and preparing the release for distribution via WordPress.org or manual downloads.

**Prerequisites**  
- GitHub repository access (e.g., `https://github.com/username/SaaSPress_Plugin`).
- WordPress plugin development environment.

**Steps**

1. **Develop and Test Changes Locally**  
   - Make changes in your local development environment (e.g., bug fixes, new features).
   - Update the plugin’s version number in the main plugin file (e.g., `my-awesome-plugin.php`):
     ```php
     /*
      * Plugin Name: My Awesome Plugin
      * Version: 1.1.0
      * Description: A plugin that does awesome things.
      */
     ```
   - Update the `readme.txt` file with the new version and changelog:
     ```
     === My Awesome Plugin ===
     Stable tag: 1.1.0

     == Changelog ==
     = 1.1.0 =
     * Added: New feature X.
     * Fixed: Bug Y.
     ```

2. **Commit Changes to GitHub**  
   - Stage and commit your changes:
     ```bash
     git add .
     git commit -m "Updated plugin to version 1.1.0 with new feature X and bug fix Y"
     ```
   - Push to the `main` branch (or your development branch):
     ```bash
     git push origin main
     ```

3. **Create a Release Tag**  
   - Tag the commit with the new version number:
     ```bash
     git tag -a v1.1.0 -m "Release version 1.1.0"
     git push origin v1.1.0
     ```
   - This tag ensures the release is easily identifiable on GitHub.

4. **Generate Release on GitHub**  
   - Go to the repository on GitHub (e.g., `https://github.com/username/my-awesome-plugin`).
   - Navigate to the "Releases" tab.
   - Click "Draft a new release."
   - Enter the tag (e.g., `v1.1.0`), title (e.g., "Version 1.1.0"), and description (copy changelog from `readme.txt`).
   - Attach a ZIP file of the plugin (optional for manual downloads):
     ```bash
     git archive -o my-awesome-plugin-1.1.0.zip v1.1.0
     ```
   - Publish the release.

5. **(Optional) Sync with WordPress.org SVN**  
   - If distributing via WordPress.org, commit changes to the SVN repository:
     - Update the `trunk` directory with the new files.
     - Tag the release in the `tags/1.1.0` directory.
     - Use SVN commands:
       ```bash
       svn cp trunk tags/1.1.0
       svn commit -m "Tagging version 1.1.0"
       ```

6. **Verify the Update**  
   - Test the update process in a WordPress staging environment (see SOP below).
   - Ensure the plugin updates correctly and functions as expected.

**Notes**  
- Always increment the version number following semantic versioning (e.g., `1.0.0` → `1.1.0` for minor updates, `2.0.0` for major changes).
- Keep the changelog detailed and user-friendly.

**Version History**  
- Last updated: February 28, 2025  
- Author: [Your Name]

---

