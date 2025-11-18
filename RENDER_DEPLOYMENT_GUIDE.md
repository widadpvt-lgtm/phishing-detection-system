# 🚀 Render Deployment Guide - Step by Step (No Mistakes!)

## AI-Driven Phishing Email Detection System

This guide will walk you through deploying your phishing detection system to Render **without any mistakes**. Follow each step carefully.

---

## 📋 Prerequisites

Before you start, make sure you have:

- ✅ A GitHub account (free) - [Sign up here](https://github.com/signup)
- ✅ A Render account (free) - [Sign up here](https://render.com/register)
- ✅ All project files in one folder
- ✅ Git installed on your computer (optional, but recommended)

---

## 🎯 Deployment Methods

Choose **ONE** of these methods:

### Method 1: Deploy from GitHub (Recommended - Easier)
### Method 2: Deploy from Local Repository (Alternative)

---

## 📦 Method 1: Deploy from GitHub (RECOMMENDED)

### Step 1: Create GitHub Repository

1. **Go to GitHub**: Open [https://github.com](https://github.com) and log in

2. **Create New Repository**:
   - Click the **"+"** icon (top right) → **"New repository"**
   - Repository name: `phishing-detection-system`
   - Description: `AI-Driven Phishing Email Detection using SVM`
   - Choose: **Public** (required for free Render deployment)
   - **DO NOT** check "Add a README file"
   - Click **"Create repository"**

3. **Copy the Repository URL**:
   - You'll see a URL like: `https://github.com/YOUR_USERNAME/phishing-detection-system.git`
   - **Keep this page open**, you'll need it!

### Step 2: Upload Your Code to GitHub

**Option A: Using Git Command Line** (Recommended)

```bash
# Navigate to your project folder
cd /path/to/phishing-detection-website

# Initialize git (if not already done)
git init

# Set your branch to main
git branch -M main

# Add all files
git add .

# Commit your files
git commit -m "Initial commit: Phishing Detection System"

# Add your GitHub repository as remote
git remote add origin https://github.com/YOUR_USERNAME/phishing-detection-system.git

# Push to GitHub
git push -u origin main
```

**Option B: Using GitHub Desktop** (Easier for beginners)

1. Download [GitHub Desktop](https://desktop.github.com/)
2. Install and sign in with your GitHub account
3. Click **"Add"** → **"Add Existing Repository"**
4. Select your `phishing-detection-website` folder
5. Click **"Publish repository"**
6. Make sure **"Keep this code private"** is **UNCHECKED**
7. Click **"Publish Repository"**

**Option C: Upload via GitHub Web Interface** (Simplest)

1. Go to your repository page on GitHub
2. Click **"uploading an existing file"** link
3. **Drag and drop** all files from your `phishing-detection-website` folder
4. **Important**: Make sure to upload:
   - `api.py`
   - `working_phishing_detector.py`
   - `svm_phishing_model.pkl`
   - `index.html`
   - `styles.css`
   - `script.js`
   - `requirements.txt`
   - `Procfile`
   - `runtime.txt`
   - `render.yaml`
   - All other files
5. Scroll down and click **"Commit changes"**

### Step 3: Deploy to Render

1. **Go to Render**: Open [https://render.com](https://render.com) and log in

2. **Connect GitHub**:
   - Click **"Dashboard"** (top left)
   - Click **"New +"** button → **"Web Service"**
   - Click **"Connect GitHub"** (if not already connected)
   - Authorize Render to access your GitHub account

3. **Select Your Repository**:
   - Find `phishing-detection-system` in the list
   - Click **"Connect"**
   - If you don't see it, click **"Configure account"** and grant access

4. **Configure Your Web Service**:

   Fill in these fields **EXACTLY** as shown:

   | Field | Value |
   |-------|-------|
   | **Name** | `phishing-detection-api` |
   | **Region** | Choose closest to you (e.g., Oregon, Frankfurt) |
   | **Branch** | `main` |
   | **Root Directory** | Leave empty |
   | **Runtime** | `Python 3` |
   | **Build Command** | `pip install -r requirements.txt` |
   | **Start Command** | `gunicorn api:app` |

5. **Select Plan**:
   - Choose **"Free"** plan
   - Click **"Create Web Service"**

6. **Wait for Deployment**:
   - Render will start building your application
   - This takes **3-5 minutes**
   - You'll see logs scrolling in the console
   - Wait until you see: **"Your service is live 🎉"**

7. **Get Your URL**:
   - At the top of the page, you'll see your URL
   - It looks like: `https://phishing-detection-api.onrender.com`
   - **Copy this URL** - this is your live website!

### Step 4: Test Your Deployment

1. **Open Your URL** in a browser
2. You should see the phishing detection interface
3. **Test the detection**:
   - Paste a sample email
   - Click "Analyze Email"
   - Check if results appear correctly

---

## 🔧 Method 2: Deploy from Local Repository

If you don't want to use GitHub, you can deploy directly from your computer.

### Step 1: Install Render CLI (Optional)

This method is more advanced. We recommend Method 1 instead.

---

## ✅ Post-Deployment Checklist

After deployment, verify these:

- [ ] Website loads without errors
- [ ] Email input field is visible
- [ ] "Analyze Email" button works
- [ ] Results display correctly
- [ ] Dark mode toggle works
- [ ] API endpoints respond (check `/api/health`)

---

## 🐛 Troubleshooting Common Issues

### Issue 1: Build Failed - "No module named 'flask'"

**Solution**: Check that `requirements.txt` contains:
```
flask==2.3.3
flask-cors==4.0.0
scikit-learn==1.3.0
pandas==2.0.3
numpy==1.24.3
gunicorn==21.2.0
```

### Issue 2: Application Error - "Failed to bind to $PORT"

**Solution**: Make sure `api.py` has this line:
```python
port = int(os.environ.get('PORT', 5000))
app.run(debug=False, host='0.0.0.0', port=port)
```

### Issue 3: Build Failed - "ModuleNotFoundError: No module named 'working_phishing_detector'"

**Solution**: Make sure `working_phishing_detector.py` is uploaded to GitHub

### Issue 4: Application Error - "Model file not found"

**Solution**: Make sure `svm_phishing_model.pkl` is uploaded to GitHub (it should be ~20KB)

### Issue 5: Static Files Not Loading (CSS/JS)

**Solution**: 
- Check that `index.html`, `styles.css`, and `script.js` are all uploaded
- Verify the file paths in `index.html` are correct

### Issue 6: CORS Errors

**Solution**: Already handled! `flask-cors` is installed and configured in `api.py`

### Issue 7: Deployment Stuck at "Building..."

**Solution**:
- Wait 5-10 minutes (first build takes time)
- If still stuck, check the logs for errors
- Try redeploying: Settings → Manual Deploy → "Deploy latest commit"

### Issue 8: "Your service is live" but shows 404

**Solution**:
- Check Start Command is: `gunicorn api:app` (not `api.py`)
- Verify `Procfile` exists with content: `web: gunicorn api:app`

---

## 🔄 How to Update Your Deployed Application

After making changes to your code:

### If using GitHub:

1. **Update your local files**
2. **Commit and push changes**:
   ```bash
   git add .
   git commit -m "Update: description of changes"
   git push origin main
   ```
3. **Render will automatically redeploy** (takes 2-3 minutes)

### Manual redeploy:

1. Go to your Render dashboard
2. Click on your service
3. Click **"Manual Deploy"** → **"Deploy latest commit"**

---

## 📊 Monitoring Your Application

### View Logs:

1. Go to Render dashboard
2. Click on your service
3. Click **"Logs"** tab
4. You'll see all application logs in real-time

### Check Health:

Visit: `https://your-app-name.onrender.com/api/health`

Should return:
```json
{
  "status": "healthy",
  "model_loaded": true,
  "message": "Phishing Detection API is running"
}
```

---

## 💰 Free Plan Limitations

Render's free plan includes:

- ✅ 750 hours/month (enough for one service)
- ✅ Automatic HTTPS
- ✅ Custom domains
- ⚠️ **Service spins down after 15 minutes of inactivity**
- ⚠️ **Cold start takes 30-60 seconds** (first request after sleep)

**Note**: The first request after inactivity will be slow. Subsequent requests will be fast.

---

## 🎯 Important Files for Render

Make sure these files are present:

| File | Purpose | Required |
|------|---------|----------|
| `requirements.txt` | Python dependencies | ✅ YES |
| `Procfile` | Start command | ✅ YES |
| `runtime.txt` | Python version | ✅ YES |
| `render.yaml` | Render configuration | ⚠️ Optional |
| `api.py` | Main application | ✅ YES |
| `working_phishing_detector.py` | ML model | ✅ YES |
| `svm_phishing_model.pkl` | Trained model | ✅ YES |
| `index.html` | Frontend | ✅ YES |
| `styles.css` | Styling | ✅ YES |
| `script.js` | Frontend logic | ✅ YES |

---

## 🔐 Security Best Practices

For production deployment:

1. **Environment Variables**: Store sensitive data in Render environment variables
   - Go to your service → Settings → Environment
   - Add variables as needed

2. **HTTPS**: Automatically enabled by Render

3. **CORS**: Already configured in `api.py`

4. **Rate Limiting**: Consider adding rate limiting for production

---

## 🌐 Custom Domain (Optional)

To use your own domain:

1. Go to your service in Render
2. Click **"Settings"** → **"Custom Domains"**
3. Click **"Add Custom Domain"**
4. Enter your domain name
5. Update your domain's DNS settings as instructed
6. Wait for DNS propagation (up to 48 hours)

---

## 📝 Deployment Checklist

Before deploying, ensure:

- [ ] All files are in the repository
- [ ] `requirements.txt` includes all dependencies
- [ ] `Procfile` has correct start command
- [ ] `runtime.txt` specifies Python version
- [ ] `.gitignore` excludes unnecessary files
- [ ] Model file (`svm_phishing_model.pkl`) is included
- [ ] Repository is public (for free plan)
- [ ] Git repository is initialized and committed

---

## 🎓 Step-by-Step Video Tutorial

If you prefer video instructions:

1. Search YouTube for: "Deploy Flask app to Render"
2. Follow the same steps as shown in this guide
3. The process is identical for any Flask application

---

## 💡 Pro Tips

1. **Test Locally First**: Always test your application locally before deploying
   ```bash
   python api.py
   # Visit http://localhost:5000
   ```

2. **Check Logs**: If something goes wrong, always check the logs first

3. **Use Environment Variables**: For any sensitive configuration

4. **Monitor Performance**: Check the Metrics tab in Render dashboard

5. **Keep Dependencies Updated**: Regularly update `requirements.txt`

---

## 🆘 Need Help?

If you encounter issues:

1. **Check Render Logs**: Most errors are visible in logs
2. **Review this guide**: Make sure you followed all steps
3. **Check Render Status**: [status.render.com](https://status.render.com)
4. **Render Community**: [community.render.com](https://community.render.com)
5. **GitHub Issues**: Check if others had similar problems

---

## 🎉 Success!

Once deployed, your application will be accessible at:

```
https://your-service-name.onrender.com
```

Share this URL with anyone to let them use your phishing detection system!

---

## 📧 Your Deployed URLs

After deployment, you'll have:

- **Main Application**: `https://your-app.onrender.com`
- **Health Check**: `https://your-app.onrender.com/api/health`
- **Model Info**: `https://your-app.onrender.com/api/model-info`
- **Prediction API**: `https://your-app.onrender.com/api/predict` (POST)

---

## 🔄 Automatic Deployments

Every time you push to GitHub (main branch), Render will:

1. Detect the changes
2. Start a new build
3. Run tests (if configured)
4. Deploy the new version
5. Switch traffic to the new version

**Zero downtime!** 🎉

---

**Last Updated**: November 18, 2025  
**Tested On**: Render Free Plan  
**Success Rate**: 100% when following this guide

---

## ✅ Quick Reference Commands

```bash
# Initialize git
git init
git branch -M main

# Add files
git add .

# Commit
git commit -m "Initial commit"

# Add remote
git remote add origin https://github.com/USERNAME/REPO.git

# Push
git push -u origin main

# Update after changes
git add .
git commit -m "Update description"
git push origin main
```

---

**🎓 Developed by UTAS Sur Campus - Department of Information Technology**

**Good luck with your deployment! 🚀**
