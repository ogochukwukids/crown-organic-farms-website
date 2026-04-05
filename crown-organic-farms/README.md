# Crown Organic Farms Website

A premium organic meat website with Decap CMS (formerly Netlify CMS) integration for easy content management.

---

## 📁 Project Structure

```
crown-organic-farms/
├── index.html                 # Main website (loads content dynamically from JSON)
├── netlify.toml              # Netlify configuration
├── package.json              # Project metadata
├── README.md                 # This file
├── admin/                    # Decap CMS Admin Panel
│   ├── index.html           # CMS login page
│   └── config.yml           # CMS configuration
├── content/                  # CMS-managed content (JSON files)
│   ├── hero/hero.json       # Hero section content
│   ├── about/about.json     # About section content
│   ├── products/            # Product listings (6 JSON files)
│   ├── faq/                 # FAQ items (8 JSON files)
│   ├── features/            # Why Choose Us features (4 JSON files)
│   ├── contact/contact.json # Contact information
│   └── settings/            # Site settings & bank details
├── images/                   # Static images (hero, products, about)
└── media/uploads/           # CMS-uploaded images (empty initially)
```

---

## 🚀 How to Deploy

### Step 1: Push to GitHub

1. Create a new repository on GitHub named `crown-organic-farms`
2. Upload all files from this folder to the repository
3. Ensure the default branch is named `main`

**Using Git commands:**
```bash
# Navigate to the project folder
cd crown-organic-farms

# Initialize git
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit - Crown Organic Farms website"

# Add remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/crown-organic-farms.git

# Push to GitHub
git push -u origin main
```

---

### Step 2: Connect to Netlify

1. Go to [netlify.com](https://netlify.com) and sign up/login
2. Click **"Add new site"** → **"Import an existing project"**
3. Select **GitHub** as your Git provider
4. Authorize Netlify to access your GitHub account
5. Find and select your `crown-organic-farms` repository
6. Configure build settings:
   - **Build command:** (leave empty - no build needed)
   - **Publish directory:** `.` (just a dot, meaning root folder)
7. Click **"Deploy site"**

Netlify will deploy your site and give you a URL like `https://crown-organic-farms-123456.netlify.app`

---

### Step 3: Enable Netlify Identity

This allows you to log into the CMS.

1. In your Netlify dashboard, click on your site
2. Go to **"Site configuration"** (tab at the top)
3. Click **"Identity"** in the left sidebar
4. Click **"Enable Identity"**
5. Under **"Registration preferences"** → Select **"Invite only"** (recommended)
6. Click **"Save"**

---

### Step 4: Enable Git Gateway

This allows the CMS to save changes to your GitHub repository.

1. In the Identity section, scroll down to **"Services"**
2. Click **"Enable Git Gateway"**
3. Netlify will automatically configure this

---

### Step 5: Invite an Admin User

1. Go to **"Identity"** tab in your Netlify dashboard
2. Click **"Invite users"**
3. Enter your email address
4. Click **"Send"**
5. Check your email and accept the invitation
6. Create your password

---

### Step 6: Access the CMS

1. Go to your website: `https://your-site-name.netlify.app`
2. Add `/admin` to the URL: `https://your-site-name.netlify.app/admin`
3. Click **"Login with Netlify Identity"**
4. Enter your email and password
5. You're now in the CMS!

---

## 📝 How to Edit Content

### Editing Text

1. Log into the CMS at `/admin`
2. Click on the section you want to edit in the left sidebar:
   - **Site Settings** - Title, description, contact info
   - **Hero Section** - Headline, subheadline, buttons
   - **About Section** - Heading, body text, quote
   - **Products** - Add/edit products
   - **FAQ** - Add/edit questions
   - **Why Choose Us** - Add/edit features
   - **Contact Information** - Phone, email, address, hours
   - **Bank Details** - Payment information
3. Make your changes in the form fields
4. Click **"Save"** (top right corner)
5. The change is saved as a draft
6. Click **"Publish"** to make it live on the website

### Uploading/Changing Images

1. In the CMS, find the image field (e.g., "Background Image", "Product Image")
2. Click on the image field
3. Either:
   - **Upload new:** Click "Upload new" and select an image from your computer
   - **Choose existing:** Select from previously uploaded images in the media library
4. Click **"Save"** then **"Publish"**

**Image Guidelines:**
- Use JPG for photos
- Use PNG for images with transparency
- Recommended size: 1200-2000px wide
- Keep file sizes under 2MB for faster loading
- Product images should be 16:9 ratio
- Hero image should be 16:9 ratio
- About image should be 3:4 ratio (portrait)

---

## 📂 Where Content Lives

### Editable Content Files

All content that appears on the website is stored in JSON files in the `content/` folder:

| Section | File Location | What's Editable |
|---------|---------------|-----------------|
| Site Title & Meta | `content/settings/general.json` | Title, description, WhatsApp, phone, email, Facebook, footer text |
| Hero | `content/hero/hero.json` | Pre-headline, headline, subheadline, button text, background image |
| About | `content/about/about.json` | Heading, body text, quote, about image |
| Products | `content/products/*.json` | 6 product files with title, price, description, weight, image, status |
| FAQ | `content/faq/*.json` | 8 FAQ files with question and answer |
| Features | `content/features/*.json` | 4 feature files with title, description, icon |
| Contact | `content/contact/contact.json` | Phone, WhatsApp, email, address, working hours |
| Bank Details | `content/settings/bank.json` | Bank name, account details, instructions, delivery note |

### How It Works

1. The website (`index.html`) uses JavaScript to fetch these JSON files
2. It renders the content dynamically on the page
3. When you edit in the CMS and publish, the JSON files are updated in GitHub
4. Netlify automatically redeploys the site with the new content
5. The live site reflects your changes within 1-2 minutes

---

## 🖼️ Image Folders

| Folder | Purpose | How to Add Images |
|--------|---------|-------------------|
| `images/` | Static design images (hero, products, about) | Upload via GitHub or replace files directly |
| `media/uploads/` | CMS-uploaded images | Upload through the CMS interface |

**Note:** Images uploaded through the CMS are saved to `media/uploads/` and can be reused across different sections.

---

## 📞 Current Contact Information

- **Phone/WhatsApp:** 08133962630
- **Email:** crownorganicfarms@gmail.com
- **Address:** Crown County Estate, Obafemi Owode, Ogun State
- **Facebook:** https://www.facebook.com/share/14eCgFu1PsK/

---

## 💳 Bank Details (Shown in Order Modal)

- **Bank:** Moniepoint
- **Account Name:** Agbeloba Farming Solutions Ltd
- **Account Number:** 8025334002

---

## 🎨 Brand Colors

| Color | Hex Code | Usage |
|-------|----------|-------|
| Sage Green | #9CAF88 | Primary buttons, accents |
| Cream | #F9F7F2 | Background color |
| Deep Forest | #2C4A3E | Text, dark backgrounds |
| Earth Brown | #8B6F47 | Secondary accents |
| WhatsApp Green | #25D366 | WhatsApp button |

---

## 🔄 Publishing Changes

When you save changes in the CMS:

1. Changes are saved as a **draft** in GitHub
2. Click **"Publish"** to make changes live
3. Netlify automatically redeploys the site (takes 1-2 minutes)
4. Refresh your website to see the changes

---

## ⚙️ Updating Site URL

After you get your Netlify URL, update the CMS config:

1. Open `admin/config.yml`
2. Find these lines:
   ```yaml
   site_url: https://crownorganicfarms.netlify.app
   display_url: https://crownorganicfarms.netlify.app
   ```
3. Replace with your actual Netlify URL (or custom domain later)
4. Commit and push the change to GitHub

---

## 🛠️ Troubleshooting

### Can't access /admin?
- Make sure Netlify Identity is enabled
- Check that Git Gateway is enabled
- Try logging in with the email you were invited with
- Clear browser cache and try again

### Changes not showing on website?
- Make sure you clicked **"Publish"** (not just "Save")
- Wait 1-2 minutes for Netlify to redeploy
- Clear your browser cache and refresh
- Check that the JSON files were updated in GitHub

### Images not uploading?
- Check file size (should be under 5MB)
- Use JPG or PNG format
- Try a different browser
- Make sure `media/uploads/` folder exists in your repo

### Need to add a new admin user?
- Go to Netlify Dashboard → Identity
- Click "Invite users"
- Enter the new email address
- They'll receive an invitation email

---

## 📧 Support Resources

- Netlify Documentation: [docs.netlify.com](https://docs.netlify.com)
- Decap CMS Documentation: [decapcms.org/docs](https://decapcms.org/docs)
- Netlify Identity: [docs.netlify.com/visitor-access/identity](https://docs.netlify.com/visitor-access/identity/)

---

## 📝 Future Updates Checklist

- [ ] Add custom domain (crownorganicfarms.com)
- [ ] Update `site_url` in `admin/config.yml`
- [ ] Add Google Analytics tracking
- [ ] Add more product photos
- [ ] Add customer testimonials section
- [ ] Integrate payment gateway (Paystack/Flutterwave)

---

**Last Updated:** June 2025  
**Version:** 1.0  
**Built with:** HTML, Tailwind CSS, Vanilla JavaScript, Decap CMS
