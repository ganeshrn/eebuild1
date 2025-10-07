# Ansible EE Build Pipeline

This repository contains Ansible Execution Environment definitions with automated CI/CD pipeline for building and publishing container images.

## 🚀 Repository Structure

```
├── .github/
│   └── workflows/
│       └── build-ee.yml          # Main CI/CD pipeline
├── my-ee/                        # EE definitions
│   └── execution-environment.yml
├── README.md                     # This file
└── .gitignore
```

## 🏗️ How It Works

1. **Automatic Detection**: The workflow automatically detects all directories containing `execution-environment.yml` files
2. **Sequential Build**: Builds EEs one by one for reliability
3. **Registry Push**: Pushes built images to your configured registry
4. **Deployment Tracking**: Creates GitHub deployments for tracking build status

## 📦 Adding New Execution Environments

1. Create a new directory for your EE:
   ```bash
   mkdir my-new-ee
   cd my-new-ee
   ```

2. Create an `execution-environment.yml` file:
   ```yaml
   version: 3
   images:
     base_image:
       name: 'registry.redhat.io/ubi9/python-311:latest'
   dependencies:
     galaxy: |
       collections:
         - name: community.general
         - name: ansible.posix
     python: |
       requests>=2.28.0
       jinja2>=3.0.0
     system: |
       git
       curl
   ```

3. Commit and push your changes:
   ```bash
   git add .
   git commit -m "Add new execution environment: my-new-ee"
   git push
   ```

4. The CI/CD pipeline will automatically build and publish your EE!

## 🔧 Configuration

### Required Secrets

Configure these secrets in your GitHub repository settings:

- `REGISTRY_USERNAME`: Username for your container registry
- `REGISTRY_PASSWORD`: Password/token for your container registry

### Workflow Configuration

Edit `.github/workflows/build-ee.yml` to update:

- **REGISTRY_URL**: Change from `quay.io` to your registry
- **REGISTRY_NAMESPACE**: Change from `change-this-namespace` to your namespace

## 📊 Monitoring Builds

### GitHub Actions
- View build status in the **Actions** tab
- Each EE builds sequentially with detailed logs
- Build artifacts are stored for 30 days

### GitHub Deployments
- Production deployments are created for main branch builds
- Track deployment history in the **Deployments** section

### Registry
- Built images are available at your configured registry
- Images are tagged with both `latest` and commit SHA

## 🎯 Using Built Images

### With ansible-navigator (Recommended)
```bash
ansible-navigator run playbook.yml \
  --execution-environment-image quay.io/your-namespace/my-ee:latest
```

### With ansible-runner
```bash
ansible-runner run . -p playbook.yml \
  --container-image quay.io/your-namespace/my-ee:latest
```

### With Ansible Automation Platform
1. Navigate to **Administration** → **Execution Environments**
2. Click **Add**
3. Enter image URL: `quay.io/your-namespace/my-ee:latest`
4. Configure pull credentials if needed

## 📚 Resources

- [Ansible Builder Documentation](https://ansible.readthedocs.io/projects/builder/)
- [Execution Environment Guide](https://docs.ansible.com/automation-controller/latest/html/userguide/execution_environments.html)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)