# Shared Hosting Complete CI/CD Solution

A complete GitHub Actions CI/CD workflow for automatically deploying Node.js, Next.js, and React applications to cPanel shared hosting environments. This solution handles multi-app deployments, environment variable management, and automated service restarts.

## 🚀 Features

- **Automated Deployment**: Deploy to cPanel shared hosting with a single push to the production branch
- **Multi-App Support**: Deploy Next.js main app, React admin panel, and Node.js API simultaneously
- **Environment Variable Protection**: Automatically preserves existing `.env` files during deployment
- **CloudLinux Integration**: Automatic service restart using CloudLinux selector
- **Optimized Builds**: Excludes unnecessary files (node_modules, cache, etc.) from deployment
- **Separate Admin Deployment**: Admin app is built and deployed independently to a separate domain
- **Error Handling**: Comprehensive error handling and logging throughout the deployment process

## 📋 Prerequisites

- GitHub repository with GitHub Actions enabled
- cPanel shared hosting account with SSH access
- CloudLinux (for automatic service restart)
- SSH key pair for server authentication
- Node.js 20+ installed on the server

## 🛠️ Setup Instructions

### 1. Repository Structure

Your repository should have the following structure:

```
your-repo/
├── .github/
│   └── workflows/
│       └── push_workflow.yml
├── admin/              # React admin app
│   ├── package.json
│   └── ...
├── api/                # Node.js API (optional)
│   ├── package.json
│   └── ...
├── package.json        # Next.js main app
└── ...
```

### 2. Configure GitHub Secrets

Add the following secret to your GitHub repository:

1. Go to your repository → **Settings** → **Secrets and variables** → **Actions**
2. Click **New repository secret**
3. Add `SSH_PRIVATE_KEY` with your private SSH key content

**To generate SSH key pair:**
```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

**Add public key to server:**
```bash
ssh-copy-id -p 25552 your_username@your_server_ip
```

### 3. Customize Workflow Configuration

Edit `.github/workflows/push_workflow.yml` and update the following:

#### Server Connection Details
```yaml
# Line 43: Update SSH port and host
ssh-keyscan -p YOUR_SSH_PORT -H YOUR_SERVER_IP >> ~/.ssh/known_hosts

# Lines 93, 98, 104: Update username, port, and IP
scp -P YOUR_SSH_PORT YOUR_USERNAME@YOUR_SERVER_IP:/tmp/
ssh -p YOUR_SSH_PORT YOUR_USERNAME@YOUR_SERVER_IP
```

#### Deployment Directories
```bash
# Lines 107-108, 121: Update paths to match your cPanel structure
APP_DIR="/home/YOUR_USERNAME/domains/YOUR_DOMAIN.com/public_html"
API_DIR="/home/YOUR_USERNAME/domains/YOUR_DOMAIN.com/api"
ADMIN_DIR="/home/YOUR_USERNAME/domains/admin.YOUR_DOMAIN.com/public_html"
```

#### CloudLinux User
```bash
# Lines 160-164, 175-179: Update username
--user YOUR_USERNAME
```

### 4. Configure Branch Trigger

By default, the workflow triggers on push to the `production` branch. To change this:

```yaml
# Lines 4-6
on:
  push:
    branches:
      - your-branch-name
```

### 5. Node.js Version

Update Node.js version if needed (default is 20):

```yaml
# Line 19
node-version: "20"
```

## 📖 How It Works

### Deployment Flow

1. **Trigger**: Push to the `production` branch
2. **Build**: 
   - Installs dependencies for main app
   - Builds Next.js application
   - Builds React admin app separately
3. **Package**: 
   - Creates optimized tarballs excluding unnecessary files
   - Separates admin build into its own tarball
4. **Upload**: 
   - Uploads tarballs to server via SCP
5. **Deploy**: 
   - Extracts files to appropriate directories
   - Preserves existing `.env` files
   - Installs production dependencies
   - Restarts services using CloudLinux selector

### Excluded Files

The following files/directories are automatically excluded from deployment:
- `node_modules/`
- `.git/`
- `.github/`
- `.next/cache/`
- `.env.local` and `.env*.local`
- `*.log`
- `.DS_Store`
- Build artifacts

## 🔧 Customization

### Adding Additional Apps

To deploy additional applications:

1. Add a build step before the deployment step
2. Create a separate tarball for the app
3. Upload it to the server
4. Add extraction and deployment logic in the SSH step

### Modifying Build Process

Edit the build steps (lines 24-36) to match your build commands:

```yaml
- name: Build Your App
  run: |
    cd your-app
    npm install
    npm run build
```

### Environment Variables

The workflow automatically preserves existing `.env` files on the server. To add new environment variables:

1. Manually add them to the server's `.env` file
2. They will be preserved during subsequent deployments

## 🐛 Troubleshooting

### SSH Connection Issues

- Verify SSH key is correctly added to GitHub secrets
- Check SSH port and server IP are correct
- Ensure public key is added to server's `~/.ssh/authorized_keys`

### Build Failures

- Check Node.js version compatibility
- Verify all dependencies are listed in `package.json`
- Review build logs in GitHub Actions

### Deployment Issues

- Verify directory paths match your cPanel structure
- Check file permissions on server
- Ensure CloudLinux selector is available and configured

### Service Restart Failures

If CloudLinux selector fails:
- Verify the app is registered in CloudLinux
- Check user permissions
- Manually restart the service if needed

## 📝 Project Structure

```
.github/
└── workflows/
    └── push_workflow.yml    # Main CI/CD workflow
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## ⚠️ Security Notes

- **Never commit SSH private keys** to the repository
- Always use GitHub Secrets for sensitive information
- Regularly rotate SSH keys
- Review and update excluded files list to prevent sensitive data deployment
- Ensure `.env` files are properly excluded from version control

## 🎯 Use Cases

- Deploying Next.js applications to shared hosting
- Managing multi-app deployments (main app + admin panel)
- Automated API deployments with environment variable protection
- CI/CD for projects hosted on cPanel/CloudLinux

## 📞 Support

If you encounter any issues or have questions, please open an issue on GitHub.

## 🙏 Acknowledgments

This workflow is designed to work with:
- GitHub Actions
- cPanel shared hosting
- CloudLinux
- Node.js applications
- Next.js framework
- React applications

---

**Made with ❤️ for the open source community**

