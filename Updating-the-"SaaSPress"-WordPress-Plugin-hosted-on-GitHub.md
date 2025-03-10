**Overview**  
This guide outlines the steps to update "SaaSPress" (a WordPress plugin) on GitHub, including version control, tagging, and preparing the release for distribution via manual downloads.

**Prerequisites**  
- Access to the GitHub repository (**[https://github.com/takes12no1/SaaSPress_Plugin](https://github.com/takes12no1/SaaSPress_Plugin)**).  
- A local WordPress development environment with Git installed.  

**Steps**  

1. **Develop and Test Changes Locally**  
   - Implement and test changes in your local development environment.  
   - Update the plugin’s version number in `saaspress.php`:  
     ```php
     /*
      * Plugin Name: SaaSPress
      * Version: 1.1.0
      * Description: A plugin to manage SaaSPress resources and tools.
      */
     ```
   - Update the plugin's version number in `update-checker.php`:  
     ```php
     new SaaSPress_Update_Checker(
         'saaspress',                          // Plugin slug
         '1.1.0',                              // Current plugin version
         'https://github.com/takes12no1/SaaSPress_Plugin/releases/latest/download/saaspress.zip'   // GitHub URL for download
     );
     ```
   - Update `readme.txt` with the new version and changelog:  
     ```
     === SaaSPress ===
     Stable tag: 1.1.0

     == Changelog ==
     = 1.1.0 =
     * Added: Feature X.
     * Fixed: Bug Y.
     ```

2. **Commit Changes to GitHub**  
   - Stage and commit the changes:  
     ```bash
     git add .
     git commit -m "Updated SaaSPress to version 1.1.0 with new feature X and bug fix Y"
     ```
   - Push to the `main` branch:  
     ```bash
     git push origin main
     ```

3. **Create a Release Tag**  
   - Tag the commit with the new version number:  
     ```bash
     git tag -a v1.1.0 -m "Release version 1.1.0"
     git push origin v1.1.0
     ```
   - This ensures the release is clearly identified on GitHub.  

4. **Generate Release on GitHub**  
   - Navigate to your repository on GitHub (**[https://github.com/takes12no1/SaaSPress_Plugin](https://github.com/takes12no1/SaaSPress_Plugin)**).  
   - Go to the "Releases" tab and click "Draft a new release."  
   - Enter the tag (`v1.1.0`), title (`Version 1.1.0`), and description (copy from `readme.txt`).  
   - Attach a ZIP file of the plugin for manual downloads:  
     ```bash
     git archive -o saaspress-1.1.0.zip v1.1.0
     ```
   - Publish the release.  

5. **Verify the Update**  
   - Install the updated plugin on a WordPress staging environment.  
   - Ensure all features work correctly before deploying it to production.  

6. **Verify the update**
- Test the update process in a WordPress staging environment (described on the page titled "SOP for Testing WordPress Plugin Updates").
- Make sure the plugin updates correctly and works as expected.  

**Notes**  
- Follow semantic versioning (`1.0.0 → 1.1.0` for minor updates, `2.0.0` for major changes).  
- Keep the changelog clear and user-friendly.  

**Version History**  
- **Last updated:** March 10, 2025  
- **Author:** SaaSPress

---

