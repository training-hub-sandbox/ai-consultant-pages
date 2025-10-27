# 🚀 GitHub Pages Publishing Demo

A comprehensive demonstration of the two main methods for configuring GitHub Pages publishing sources, based on the [official GitHub documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## 📋 What This Demo Includes

This repository demonstrates both GitHub Pages publishing methods:

1. **Branch Publishing** - Deploy directly from a specific branch and folder
2. **GitHub Actions Workflow** - Use custom workflows for more control over the build and deployment process

## 🌐 Live Demo

Once you set up GitHub Pages for this repository, you can access:

- **Main Demo Page**: `https://username.github.io/repository-name/`
- **Branch Publishing Demo**: `https://username.github.io/repository-name/docs/branch-demo.html`

## 📁 Repository Structure

```
ai-consultant-pages/
├── docs/                           # Branch publishing demo folder
│   ├── index.html                  # Default page for /docs publishing
│   └── branch-demo.html            # Branch publishing explanation
├── .github/
│   └── workflows/
│       ├── pages.yml               # GitHub Actions workflow for Pages
│       └── pages-examples.yml      # Additional workflow examples
├── index.html                      # Main demo page (root)
├── styles.css                      # Shared CSS styles
└── README.md                       # This file
```

## 🛠️ Setup Instructions

### Method 1: Branch Publishing (Recommended for Simple Sites)

This is the simpler method - GitHub automatically publishes content when you push to a designated branch.

#### Steps:
1. **Navigate to your repository** on GitHub
2. Go to **Settings** → **Pages**
3. Under "Build and deployment" → "Source", select **"Deploy from a branch"**
4. Choose your publishing source:
   - **Branch**: `main` (or your preferred branch)
   - **Folder**: `/docs` (or `/` for root directory)
5. Click **Save**

#### Publishing Options:
- **Root directory (`/`)** of any branch
- **`/docs` folder** of any branch
- **Any branch** entirely

#### ✅ Pros:
- Simple, no configuration needed
- Automatic deployment on push
- Built-in Jekyll processing
- Good for static sites and documentation

#### ❌ Cons:
- Limited customization options
- No control over build process
- Must use Jekyll or static files

### Method 2: GitHub Actions Workflow (Advanced)

Use custom workflows for more control over the build and deployment process.

#### Steps:
1. **Navigate to your repository** on GitHub
2. Go to **Settings** → **Pages**
3. Under "Build and deployment" → "Source", select **"GitHub Actions"**
4. Create a workflow file in `.github/workflows/` (see `pages.yml` in this repo)
5. Configure your build and deployment steps
6. Push the workflow file to trigger the first deployment

#### ✅ Pros:
- Full control over build process
- Support for any static site generator
- Custom deployment logic
- Environment protection rules
- Build caching and optimization

#### ❌ Cons:
- More complex setup
- Requires YAML configuration knowledge
- Need to maintain workflow files

## 🔧 Workflow Configuration

The included `pages.yml` workflow demonstrates:

- **Trigger**: Runs on push to `main` branch and manual dispatch
- **Permissions**: Proper GitHub Pages deployment permissions
- **Concurrency**: Prevents conflicting deployments
- **Jobs**: Separate build and deploy jobs for better organization

### Key Actions Used:
- `actions/checkout@v4` - Check out repository contents
- `actions/configure-pages@v4` - Configure GitHub Pages
- `actions/jekyll-build-pages@v1` - Build with Jekyll
- `actions/upload-pages-artifact@v3` - Upload built site
- `actions/deploy-pages@v4` - Deploy to GitHub Pages

## 🎨 Customization Options

### For Branch Publishing:
- **Jekyll themes**: Use `_config.yml` to set themes
- **Custom layouts**: Add `_layouts` folder
- **Includes**: Use `_includes` for reusable components
- **Sass/SCSS**: Automatic compilation supported
- **Disable Jekyll**: Add `.nojekyll` file for static-only

### For GitHub Actions:
- **Custom build tools**: Node.js, Python, Ruby, etc.
- **Multiple environments**: Staging and production
- **Build optimizations**: Minification, compression
- **Testing**: Run tests before deployment
- **Notifications**: Slack, email, etc.

## 🔒 Security Considerations

- **Public accessibility**: GitHub Pages sites are publicly accessible, even for private repos (on paid plans)
- **Sensitive data**: Never include API keys, passwords, or sensitive information
- **Environment protection**: Use deployment environments for additional security
- **Branch protection**: Protect your main branch with required reviews

## 🚨 Troubleshooting

### Common Issues:

1. **Site not updating**:
   - Check that someone with admin permissions pushed changes
   - Verify the publishing source configuration
   - Look for build errors in the Actions tab

2. **404 errors**:
   - Ensure `index.html` exists in the publishing directory
   - Check file paths and case sensitivity
   - Verify the publishing source folder setting

3. **Build failures**:
   - Check the Actions tab for error logs
   - Verify workflow YAML syntax
   - Ensure all required files are present

4. **Custom domain issues**:
   - Configure custom domain in repository settings, not just CNAME file
   - Allow time for DNS propagation
   - Check DNS records with your domain provider

### Debug Steps:
1. **Check Actions tab** for workflow runs and errors
2. **Review Pages settings** in repository settings
3. **Verify file structure** matches expected format
4. **Test locally** if using Jekyll or custom build process

## 📚 Additional Resources

- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Jekyll Documentation](https://jekyllrb.com/docs/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Custom Domains for GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)

## 🤝 Contributing

Feel free to improve this demo by:
- Adding more workflow examples
- Improving documentation
- Fixing issues or typos
- Adding new demo pages

## 📄 License

This demo is provided as-is for educational purposes. Feel free to use and modify as needed.

---

**Happy publishing with GitHub Pages! 🎉**