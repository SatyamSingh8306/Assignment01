# GitHub Actions CI/CD Setup Guide

This guide will help you set up automated deployment of your Mini RAG Agent to Render using GitHub Actions.

## 🚀 **Overview**

The CI/CD pipeline will:
1. **Test** your application on every push/PR
2. **Security scan** your code for vulnerabilities
3. **Build** a Docker image
4. **Deploy** to Render automatically
5. **Health check** the deployed service
6. **Notify** deployment status

## 📋 **Prerequisites**

1. **GitHub Repository**: Your code must be in a GitHub repository
2. **Render Account**: You need a Render account with a web service created
3. **GitHub Actions**: Enabled on your repository

## 🔧 **Step 1: Create Render Web Service**

### 1.1 Go to Render Dashboard
- Visit [render.com](https://render.com)
- Sign in or create an account
- Click "New +" → "Web Service"

### 1.2 Connect Your Repository
- Connect your GitHub repository
- Choose the branch (usually `main` or `master`)
- Set the following configuration:

```yaml
Name: mini-rag-agent
Environment: Python 3
Build Command: pip install -r requirements.txt
Start Command: uvicorn app.main:app --host 0.0.0.0 --port $PORT
Plan: Free
```

### 1.3 Set Environment Variables
In Render dashboard, go to Environment → Environment Variables:

```env
GROQ_API_KEY=your_groq_api_key_here
PINECONE_API_KEY=your_pinecone_api_key_here
PINECONE_ENVIRONMENT=your_pinecone_environment_here
PINECONE_INDEX_NAME=rag-documents
```

### 1.4 Deploy and Get Service ID
- Click "Create Web Service"
- Wait for initial deployment
- Note your **Service ID** from the URL: `https://dashboard.render.com/web/your-service-id`

## 🔑 **Step 2: Get Render API Key**

### 2.1 Generate API Key
- Go to [render.com/account/api-keys](https://render.com/account/api-keys)
- Click "Create API Key"
- Give it a name (e.g., "GitHub Actions")
- Copy the generated API key

## ⚙️ **Step 3: Configure GitHub Secrets**

### 3.1 Go to Repository Settings
- In your GitHub repository, go to **Settings** → **Secrets and variables** → **Actions**

### 3.2 Add Required Secrets
Click "New repository secret" and add:

| Secret Name | Value | Description |
|-------------|-------|-------------|
| `RENDER_SERVICE_ID` | `your-service-id` | The service ID from Render dashboard |
| `RENDER_API_KEY` | `your-api-key` | The API key from Render account |

**Example:**
```
RENDER_SERVICE_ID: abc123def456
RENDER_API_KEY: rnd_1234567890abcdef1234567890abcdef12345678
```

## 🎯 **Step 4: Test the Pipeline**

### 4.1 Push to Main Branch
```bash
git add .
git commit -m "Add CI/CD pipeline"
git push origin main
```

### 4.2 Monitor GitHub Actions
- Go to **Actions** tab in your repository
- You should see "Deploy Mini RAG Agent to Render" workflow running
- Monitor the progress and check for any errors

## 📊 **Pipeline Stages**

### **Stage 1: Test**
- ✅ Install dependencies
- ✅ Run unit tests
- ✅ Generate coverage report
- ✅ Upload to Codecov

### **Stage 2: Security Scan**
- ✅ Run Bandit security scanner
- ✅ Check for common vulnerabilities
- ✅ Upload scan results

### **Stage 3: Build & Deploy**
- ✅ Code linting (flake8, black, isort)
- ✅ Build Docker image
- ✅ Test Docker image
- ✅ Trigger Render deployment
- ✅ Wait for deployment completion
- ✅ Health check deployed service

### **Stage 4: Notify**
- ✅ Comment on PRs with deployment status
- ✅ Provide deployment logs links
- ✅ Success/failure notifications

## 🔍 **Monitoring & Debugging**

### **View Workflow Logs**
1. Go to **Actions** tab
2. Click on the workflow run
3. Click on the job (e.g., "Build and Deploy to Render")
4. Click on individual steps to see detailed logs

### **Common Issues & Solutions**

#### **Issue: Render credentials not configured**
```
⚠️  Render credentials not configured. Skipping deployment.
Please set RENDER_SERVICE_ID and RENDER_API_KEY secrets in GitHub.
```

**Solution**: Verify GitHub secrets are set correctly

#### **Issue: Service health check failed**
```
❌ Service health check failed after deployment
```

**Solution**: 
1. Check Render dashboard for deployment status
2. Verify environment variables are set
3. Check application logs in Render

#### **Issue: Build failed**
```
❌ Build failed
```

**Solution**:
1. Check Dockerfile syntax
2. Verify requirements.txt dependencies
3. Check Python version compatibility

## 🎉 **Success Indicators**

When everything works correctly, you'll see:

```
🎉 Deployment successful! Service is running at: https://your-app.onrender.com
✅ Service is healthy and responding!
```

## 🔄 **Automatic Deployments**

### **Triggers**
- **Push to main/master**: Automatic deployment
- **Pull Request**: Test and security scan only
- **Manual**: Use "workflow_dispatch" trigger

### **Deployment Flow**
1. Code pushed to main branch
2. GitHub Actions workflow starts
3. Tests and security scans run
4. Docker image built and tested
5. Render deployment triggered via API
6. Health checks performed
7. Success notification sent

## 🛡️ **Security Features**

### **Security Scanning**
- **Bandit**: Python security linter
- **Dependency scanning**: Checks for known vulnerabilities
- **Code quality**: Enforces coding standards

### **Secrets Management**
- API keys stored as GitHub secrets
- Never exposed in logs or code
- Encrypted at rest

## 📈 **Performance & Optimization**

### **Caching**
- Python dependencies cached between runs
- Docker layers cached for faster builds
- Optimized for quick feedback

### **Parallel Execution**
- Test and security scan run in parallel
- Deployment only after all checks pass
- Efficient resource utilization

## 🔧 **Customization Options**

### **Modify Trigger Branches**
Edit `.github/workflows/deploy.yml`:

```yaml
on:
  push:
    branches: [ main, develop, staging ]  # Add more branches
```

### **Add More Tests**
```yaml
- name: Run additional tests
  run: |
    pip install pytest-mock pytest-asyncio
    pytest tests/ -v --cov=app
```

### **Custom Health Checks**
```yaml
- name: Custom health check
  run: |
    curl -f "$SERVICE_URL/api/health" | jq '.status == "healthy"'
```

## 📞 **Support & Troubleshooting**

### **GitHub Actions Issues**
- Check workflow syntax in `.github/workflows/deploy.yml`
- Verify secrets are set correctly
- Check GitHub Actions permissions

### **Render Deployment Issues**
- Verify service configuration in Render dashboard
- Check environment variables
- Review deployment logs

### **Application Issues**
- Test locally first: `python test_api.py`
- Check application logs in Render
- Verify API keys and configurations

## 🎯 **Next Steps**

1. **Monitor first deployment** to ensure everything works
2. **Set up monitoring** for your deployed service
3. **Configure alerts** for deployment failures
4. **Add custom domain** if needed
5. **Set up staging environment** for testing

## 🔗 **Useful Links**

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Render API Documentation](https://render.com/docs/api)
- [Docker Documentation](https://docs.docker.com/)
- [Python Testing Guide](https://docs.pytest.org/)

---

**🎉 Congratulations!** You now have a fully automated CI/CD pipeline that will deploy your Mini RAG Agent to Render on every push to the main branch.
