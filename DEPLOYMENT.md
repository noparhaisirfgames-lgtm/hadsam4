# Deployment Guide for hadsam.store

This guide will help you deploy your Hadsam e-commerce site to the hadsam.store domain.

## Pre-Deployment Checklist

- [x] Supabase database configured
- [x] Environment variables set (.env file)
- [x] Google Analytics configured
- [x] Social media links configured
- [x] Contact information updated
- [x] Product images hosted

## Deployment Options

### Option 1: Vercel (Recommended)

Vercel offers the best developer experience with automatic deployments and custom domain configuration.

#### Steps:

1. **Deploy via Vercel Dashboard**:
   - Go to [vercel.com](https://vercel.com)
   - Click "Add New Project"
   - Import your Git repository
   - Configure environment variables:
     - `VITE_SUPABASE_URL`: Your Supabase project URL
     - `VITE_SUPABASE_ANON_KEY`: Your Supabase anon key
   - Click "Deploy"

2. **Connect Custom Domain**:
   - Go to Project Settings > Domains
   - Add `hadsam.store` and `www.hadsam.store`
   - Update your domain's DNS records:
     ```
     Type: CNAME
     Name: www
     Value: cname.vercel-dns.com

     Type: A
     Name: @
     Value: 76.76.21.21
     ```
   - Wait for DNS propagation (5-30 minutes)

3. **Enable HTTPS**:
   - Vercel automatically provisions SSL certificates
   - Force HTTPS in project settings

### Option 2: Netlify

#### Steps:

1. **Deploy via Netlify**:
   - Go to [netlify.com](https://netlify.com)
   - Click "Add new site" > "Import an existing project"
   - Connect your Git repository
   - Build settings:
     - Build command: `npm run build`
     - Publish directory: `dist`
   - Add environment variables in Site settings > Environment variables

2. **Add Custom Domain**:
   - Go to Site settings > Domain management
   - Click "Add custom domain"
   - Enter `hadsam.store`
   - Update DNS records at your domain registrar:
     ```
     Type: A
     Name: @
     Value: 75.2.60.5

     Type: CNAME
     Name: www
     Value: [your-site].netlify.app
     ```

3. **Enable HTTPS**:
   - Automatically enabled by Netlify
   - Force HTTPS in domain settings

### Option 3: Traditional Hosting (cPanel/VPS)

#### Steps:

1. **Build the project locally**:
   ```bash
   npm run build
   ```

2. **Upload files**:
   - Upload all files from the `dist` folder to your web server's public directory
   - Common paths: `/public_html`, `/www`, `/htdocs`

3. **Configure server** - See .htaccess file for Apache configuration

4. **Configure DNS**:
   - Point `hadsam.store` to your server's IP address
   - A Record: `@ -> Your_Server_IP`
   - CNAME Record: `www -> hadsam.store`

5. **Enable HTTPS**:
   - Install SSL certificate (Let's Encrypt recommended)
   - Configure SSL in your hosting control panel

## Environment Variables

Make sure to set these environment variables in your deployment platform:

```
VITE_SUPABASE_URL=https://gxfzymsqduvkmdzyqfvq.supabase.co
VITE_SUPABASE_ANON_KEY=your_anon_key_here
```

## Post-Deployment Checklist

- [ ] Test all pages load correctly
- [ ] Verify SSL certificate is active
- [ ] Test product browsing and search
- [ ] Test cart functionality
- [ ] Test checkout process (form submission)
- [ ] Verify Google Analytics is tracking
- [ ] Test on mobile devices
- [ ] Check page load speed
- [ ] Test authentication flow
- [ ] Verify Supabase connection

## Domain Configuration at Registrar

1. **Log into your domain registrar** (GoDaddy, Namecheap, Google Domains, etc.)
2. **Find DNS settings** (usually under "DNS Management" or "Name Servers")
3. **Add the DNS records** as specified by your hosting provider
4. **Save changes** and wait for propagation (5-30 minutes, up to 48 hours)

## Testing Your Deployment

After deployment, test these URLs:
- https://hadsam.store
- https://www.hadsam.store
- https://hadsam.store/products
- https://hadsam.store/about

## Troubleshooting

### Site Not Loading
- Check DNS propagation: Use [whatsmydns.net](https://whatsmydns.net)
- Verify build completed successfully
- Check browser console for errors

### 404 Errors on Routes
- Ensure SPA routing is configured
- Verify deployment includes all build files

### Environment Variables Not Working
- Ensure variables are prefixed with `VITE_`
- Rebuild after adding environment variables

### Supabase Connection Issues
- Verify Supabase URL and keys are correct
- Check if Supabase project is active

## Continuous Deployment

Both Vercel and Netlify support automatic deployments:
- Push to your main branch → Automatic deployment
- Pull requests → Preview deployments

## Performance Optimization

After deployment:
1. Enable CDN (included with Vercel/Netlify)
2. Configure caching headers
3. Enable compression (gzip/brotli)
4. Optimize images (already using external CDN)
5. Monitor with Google PageSpeed Insights
