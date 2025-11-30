# 🚂 Railway Deployment Guide

## Quick Deploy to Railway

### Prerequisites
- GitHub account
- Railway account (sign up at https://railway.app)

### Step-by-Step Deployment

#### 1. Prepare Your Repository

```bash
# Initialize git (if not already done)
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit - Discord Account Manager"

# Create GitHub repository and push
git remote add origin https://github.com/YOUR_USERNAME/discord-account-manager-web.git
git branch -M main
git push -u origin main
```

#### 2. Deploy on Railway

1. **Go to Railway**
   - Visit https://railway.app
   - Click "Login" and sign in with GitHub

2. **Create New Project**
   - Click "New Project"
   - Select "Deploy from GitHub repo"
   - Authorize Railway to access your repositories
   - Select `discord-account-manager-web` repository

3. **Add MongoDB Database**
   - In your project, click "New"
   - Select "Database"
   - Choose "Add MongoDB"
   - Railway will provision a MongoDB instance automatically

4. **Configure Environment Variables**
   
   Click on your web service → "Variables" tab → "RAW Editor"
   
   Add these variables:
   ```
   NODE_ENV=production
   JWT_SECRET=CHANGE_THIS_TO_RANDOM_STRING_32_CHARS
   SESSION_SECRET=CHANGE_THIS_TO_RANDOM_STRING_32_CHARS
   MONGODB_URI=${{MongoDB.MONGO_URL}}
   PORT=${{PORT}}
   ```

   **Generate Secure Secrets:**
   
   On Windows PowerShell:
   ```powershell
   -join ((65..90) + (97..122) + (48..57) | Get-Random -Count 32 | % {[char]$_})
   ```
   
   On Linux/Mac:
   ```bash
   openssl rand -base64 32
   ```

5. **Deploy**
   - Railway will automatically detect your `package.json`
   - It will install dependencies and start your app
   - Wait for deployment to complete (usually 2-3 minutes)

6. **Get Your URL**
   - Go to "Settings" tab
   - Under "Domains", click "Generate Domain"
   - Your app will be available at: `https://your-app-name.up.railway.app`

#### 3. Verify Deployment

1. Open your Railway URL
2. You should see the login/register page
3. Create an account
4. Test adding a Discord account

### Environment Variables Explained

| Variable | Description | Example |
|----------|-------------|---------|
| `NODE_ENV` | Environment mode | `production` |
| `PORT` | Server port (auto-set by Railway) | `${{PORT}}` |
| `MONGODB_URI` | MongoDB connection string | `${{MongoDB.MONGO_URL}}` |
| `JWT_SECRET` | Secret for JWT tokens | Random 32+ char string |
| `SESSION_SECRET` | Secret for sessions | Random 32+ char string |

### Troubleshooting

#### Build Fails
- Check logs in Railway dashboard
- Ensure all dependencies are in `package.json`
- Verify Node.js version compatibility

#### Can't Connect to Database
- Make sure MongoDB service is running
- Check `MONGODB_URI` variable is set to `${{MongoDB.MONGO_URL}}`
- Verify both services are in the same project

#### App Crashes on Start
- Check environment variables are set correctly
- Review logs for error messages
- Ensure `PORT` is set to `${{PORT}}`

#### 502 Bad Gateway
- Wait a few minutes for deployment to complete
- Check if the app is listening on the correct port
- Review server logs

### Updating Your App

```bash
# Make changes to your code
git add .
git commit -m "Update: description of changes"
git push

# Railway will automatically redeploy
```

### Monitoring

- **Logs**: Click on your service → "Logs" tab
- **Metrics**: View CPU, Memory, Network usage
- **Deployments**: See deployment history

### Custom Domain (Optional)

1. Go to Settings → Domains
2. Click "Custom Domain"
3. Enter your domain name
4. Add the CNAME record to your DNS provider
5. Wait for DNS propagation (up to 48 hours)

### Scaling

Railway automatically scales based on usage. For more control:
- Go to Settings → Resources
- Adjust memory and CPU limits
- Enable auto-scaling if needed

### Backup Database

```bash
# Install Railway CLI
npm i -g @railway/cli

# Login
railway login

# Link to your project
railway link

# Backup MongoDB
railway run mongodump --uri="$MONGODB_URI" --out=./backup
```

### Cost Estimation

Railway offers:
- **Free Tier**: $5 credit/month (good for testing)
- **Hobby Plan**: $5/month + usage
- **Pro Plan**: $20/month + usage

Estimated monthly cost for this app:
- Small usage: ~$5-10/month
- Medium usage: ~$15-25/month

### Security Best Practices

1. ✅ Use strong, random secrets
2. ✅ Enable 2FA on Railway account
3. ✅ Regularly update dependencies
4. ✅ Monitor logs for suspicious activity
5. ✅ Use environment variables for all secrets
6. ✅ Never commit `.env` file to git

### Support

- Railway Docs: https://docs.railway.app
- Railway Discord: https://discord.gg/railway
- GitHub Issues: Create an issue in your repository

---

## Alternative: Deploy with Railway CLI

```bash
# Install Railway CLI
npm i -g @railway/cli

# Login
railway login

# Initialize project
railway init

# Add MongoDB
railway add

# Deploy
railway up

# Open in browser
railway open
```

---

**🎉 Congratulations!** Your Discord Account Manager is now live on Railway!
