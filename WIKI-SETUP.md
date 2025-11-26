# Setting Up the GitHub Wiki

This guide will help you convert your `/docs` folder into a GitHub Wiki for the Coin Flip Game project.

## Prerequisites

- Git installed on your system
- Access to push to the GitHub repository
- PowerShell (for running the setup script)

## Step-by-Step Instructions

### 1. Initialize the Wiki on GitHub

GitHub wikis need to be initialized through the web interface first:

1. Go to your repository: https://github.com/jwp528/Coin-Flip-Game
2. Click on the **"Wiki"** tab at the top
3. Click **"Create the first page"** button
4. Enter any title and content (you can delete this later)
5. Click **"Save Page"**

This creates the wiki repository that we can clone.

### 2. Clone the Wiki Repository

Open PowerShell and run:

```powershell
cd D:\Personal
git clone https://github.com/jwp528/Coin-Flip-Game.wiki.git
```

This will create a `Coin-Flip-Game.wiki` directory.

### 3. Run the Setup Script

Execute the automated setup script:

```powershell
cd D:\Personal\Coin-Flip-Game
.\scripts\setup-wiki.ps1
```

The script will:
- ? Copy all documentation files from `/docs` to the wiki
- ? Rename files to wiki naming convention (e.g., `Getting-Started.md`)
- ? Update all internal links to work with wiki structure
- ? Create a navigation sidebar (`_Sidebar.md`)
- ? Create `Home.md` as the wiki homepage

### 4. Review and Commit Changes

Navigate to the wiki directory and review the changes:

```powershell
cd D:\Personal\Coin-Flip-Game.wiki
git status
```

If everything looks good, commit and push:

```powershell
git add .
git commit -m "Initialize wiki with documentation from /docs folder"
git push origin master
```

### 5. Verify the Wiki

Visit your wiki at: **https://github.com/jwp528/Coin-Flip-Game/wiki**

You should see:
- Home page with the main README content
- Sidebar navigation on the right
- All documentation pages accessible

## Wiki Structure

The setup script creates the following wiki pages:

| Wiki Page | Source File | Description |
|-----------|-------------|-------------|
| `Home.md` | `docs/README.md` | Wiki homepage with overview |
| `Getting-Started.md` | `docs/getting-started.md` | New player guide |
| `Gameplay-Guide.md` | `docs/gameplay-guide.md` | Complete gameplay mechanics |
| `Unlock-System.md` | `docs/unlock-system.md` | Unlock conditions and rarities |
| `Coin-Effects.md` | `docs/coin-effects.md` | Main coin effects guide |
| `Coin-Effects-System.md` | `docs/CoinEffectsSystem.md` | Technical effects documentation |
| `Combo-Effects-Guide.md` | `docs/ComboEffectsGuide.md` | Combo mechanics guide |
| `Data-Privacy.md` | `docs/data-privacy.md` | Privacy and data information |
| `Technical-Architecture.md` | `docs/technical-architecture.md` | Developer documentation |
| `_Sidebar.md` | *Generated* | Wiki navigation sidebar |

## Sidebar Navigation

The `_Sidebar.md` provides easy navigation:

```markdown
## ?? Coin Flip Game Wiki

### ?? Getting Started
- [Home](Home)
- [Getting Started](Getting-Started)

### ?? Guides
- [Gameplay Guide](Gameplay-Guide)
- [Unlock System](Unlock-System)
- [Coin Effects](Coin-Effects)
- [Combo Effects Guide](Combo-Effects-Guide)

### ?? Technical
- [Coin Effects System](Coin-Effects-System)
- [Technical Architecture](Technical-Architecture)

### ?? Other
- [Data & Privacy](Data-Privacy)
```

## Updating the Wiki

To update the wiki in the future:

1. Make changes to files in `/docs` folder (in main repo)
2. Clone the wiki repo (if not already cloned)
3. Run the setup script again to sync changes
4. Commit and push to the wiki repository

Or manually:

```powershell
cd D:\Personal\Coin-Flip-Game.wiki
# Edit wiki files directly
git add .
git commit -m "Update documentation"
git push origin master
```

## Important Notes

### Wiki vs Documentation Folder

- **`/docs` folder**: Lives in your main repository, version-controlled with code
- **Wiki**: Separate Git repository (`.wiki`), easier for non-technical contributors

You can maintain both:
- Keep `/docs` as the source of truth
- Sync to wiki periodically using the setup script
- Or manage wiki directly (it's just markdown!)

### Link Formatting

Wiki links don't use `.md` extensions:
- ? `[Getting Started](getting-started.md)`
- ? `[Getting Started](Getting-Started)`

The setup script automatically converts these for you.

### File Naming Convention

GitHub wikis use title case with hyphens:
- `getting-started.md` ? `Getting-Started.md`
- `coin-effects.md` ? `Coin-Effects.md`

## Troubleshooting

### "Repository not found" error when cloning

**Solution**: You need to initialize the wiki first through GitHub's web interface (Step 1).

### Links are broken after setup

**Solution**: The script updates common link patterns. If you have custom links, you may need to update them manually.

### Changes not showing on GitHub

**Solution**: 
1. Make sure you pushed to the wiki repo: `git push origin master`
2. Hard refresh the wiki page in your browser (Ctrl+F5)
3. Check that you're in the correct directory: `D:\Personal\Coin-Flip-Game.wiki`

### Want to revert changes

**Solution**: The setup script creates backups in the wiki directory:
```powershell
cd D:\Personal\Coin-Flip-Game.wiki\backup_YYYYMMDD_HHMMSS
# Copy files back if needed
```

## Automation (Optional)

To automatically sync `/docs` to wiki on every commit, create a GitHub Action:

```yaml
# .github/workflows/sync-wiki.yml
name: Sync Docs to Wiki

on:
  push:
    branches: [main]
    paths:
      - 'docs/**'

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Sync to Wiki
        uses: joeizzard/action-wiki-sync@v1
        with:
          username: jwp528
          access_token: ${{ secrets.GITHUB_TOKEN }}
          wiki_source_repo: 'jwp528/Coin-Flip-Game'
          wiki_target_repo: 'jwp528/Coin-Flip-Game.wiki'
          source_directory: 'docs'
```

## Additional Resources

- [GitHub Wiki Documentation](https://docs.github.com/en/communities/documenting-your-project-with-wikis)
- [Markdown Guide](https://www.markdownguide.org/)
- [GitHub Flavored Markdown](https://github.github.com/gfm/)

---

**Questions?** Open an issue on the main repository or check the [Technical Architecture](Technical-Architecture) wiki page.
