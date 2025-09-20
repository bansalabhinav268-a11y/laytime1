# 🚀 Vercel Environment Setup Guide

This guide explains how to set up environment variables for deploying your Student Registration Website on Vercel.

## 📋 Prerequisites

- GitHub repository with your code (follow `GITHUB_UPLOAD_GUIDE.md` first)
- Vercel account (free at [vercel.com](https://vercel.com))
- Supabase project with API keys

## 🔧 Files Created for Vercel

### `vercel.json` Configuration
This file tells Vercel how to build and deploy your application:
- Uses Vite framework
- Builds to `dist/` directory
- References environment variables securely

## 🌍 Setting Up Environment Variables in Vercel

### Step 1: Deploy from GitHub
1. Go to [vercel.com](https://vercel.com) and sign in
2. Click "New Project"
3. Import your GitHub repository
4. Vercel will detect it's a Vite project automatically
5. **Don't deploy yet** - we need to add environment variables first

### Step 2: Add Environment Variables
In your Vercel project dashboard:

1. Go to **Settings** → **Environment Variables**
2. Add these variables:

#### Variable 1: VITE_SUPABASE_URL
```
Name: VITE_SUPABASE_URL
Value: https://kooevkhzbdxigmyjthwz.supabase.co
Environments: ✅ Production ✅ Preview ✅ Development
```

#### Variable 2: VITE_SUPABASE_ANON_KEY
```
Name: VITE_SUPABASE_ANON_KEY
Value: [Your Supabase anon key from .env.local]
Environments: ✅ Production ✅ Preview ✅ Development
```

### Step 3: Get Your Supabase Keys
If you need to find your Supabase keys:

1. Go to [supabase.com](https://supabase.com)
2. Open your project dashboard
3. Navigate to **Settings** → **API**
4. Copy:
   - **Project URL** (for VITE_SUPABASE_URL)
   - **anon public key** (for VITE_SUPABASE_ANON_KEY)

## 🚀 Deployment Process

### Option 1: Deploy via Vercel Dashboard
1. After adding environment variables, click **Deploy**
2. Vercel will build and deploy automatically
3. You'll get a live URL like `https://your-app.vercel.app`

### Option 2: Deploy via Vercel CLI
```bash
# Install Vercel CLI
npm i -g vercel

# Login to Vercel
vercel login

# Deploy from your project directory
vercel

# Follow the prompts:
# ? Set up and deploy "d:\Student Registration Website"? [Y/n] y
# ? Which scope do you want to deploy to? [Your account]
# ? Link to existing project? [N/y] n
# ? What's your project's name? student-registration-website
# ? In which directory is your code located? ./
```

## 🔍 Verify Deployment

After deployment:

### ✅ Check These Work:
1. **Registration Form**: Can submit new registrations
2. **Data Persistence**: Check if data saves to Supabase
3. **Responsive Design**: Test on mobile devices
4. **Performance**: Page loads quickly

### 🐛 Common Issues & Solutions:

#### Issue: "Supabase client not initialized"
**Solution**: Check environment variables in Vercel dashboard
- Ensure variable names match exactly: `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`
- Redeploy after adding variables

#### Issue: Build fails
**Solution**: Check build logs in Vercel dashboard
- Common fix: Ensure `package.json` has correct build script
- Verify all dependencies are in `package.json`

#### Issue: 404 errors on refresh
**Solution**: Add to `vercel.json`:
```json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

## 🌐 Custom Domain (Optional)

### Add Your Own Domain:
1. In Vercel dashboard, go to **Settings** → **Domains**
2. Add your domain (e.g., `mystudentapp.com`)
3. Follow DNS configuration instructions
4. Vercel provides free SSL certificates

## 📊 Monitoring & Analytics

### Built-in Vercel Analytics:
1. Go to **Analytics** tab in your project
2. View page views, performance metrics
3. Monitor Core Web Vitals

### Optional: Add Vercel Speed Insights
Add to your `index.html`:
```html
<script>
  window.va = window.va || function () { (window.vaq = window.vaq || []).push(arguments); };
</script>
<script defer src="/_vercel/speed-insights/script.js"></script>
```

## 🔄 Automatic Deployments

Vercel automatically deploys when you:
- Push to your main branch (production)
- Create pull requests (preview deployments)
- Merge branches

### Branch Deployments:
- `main` branch → Production URL
- Other branches → Preview URLs
- Pull requests → Automatic preview links

## 🛡️ Security Best Practices

### Environment Variables:
- ✅ Never commit `.env.local` to GitHub
- ✅ Use Vercel's environment variable system
- ✅ Different keys for different environments if needed

### Supabase Security:
- ✅ Enable Row Level Security (RLS)
- ✅ Configure proper database policies
- ✅ Monitor API usage in Supabase dashboard

## 📱 Testing Your Live Site

### Test Checklist:
- [ ] Registration form submits successfully
- [ ] Data appears in Supabase dashboard
- [ ] Site works on mobile devices
- [ ] All images and assets load
- [ ] No console errors in browser
- [ ] Fast loading times

## 🆘 Support & Troubleshooting

### Vercel Resources:
- [Vercel Documentation](https://vercel.com/docs)
- [Vite on Vercel Guide](https://vercel.com/guides/deploying-vite-to-vercel)
- [Environment Variables Guide](https://vercel.com/docs/concepts/projects/environment-variables)

### Quick Debug Commands:
```bash
# Check build locally
npm run build

# Preview build locally
npm run preview

# Check Vercel deployment logs
vercel logs [deployment-url]
```

---

**🎉 Congratulations!** Your Student Registration Website is now live on Vercel with proper environment configuration!