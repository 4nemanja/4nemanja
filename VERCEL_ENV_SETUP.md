# Vercel Environment Variables Setup

This document outlines the environment variables that need to be configured in your Vercel project for the video functionality to work properly.

## Required Environment Variables

Add these environment variables to your Vercel project settings:

### Supabase Configuration
```
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
```

## How to Set Environment Variables in Vercel

1. Go to your Vercel dashboard
2. Select your project (bluecraft-leads-website)
3. Go to Settings → Environment Variables
4. Add each variable with the following settings:
   - **Name**: The variable name (e.g., `NEXT_PUBLIC_SUPABASE_URL`)
   - **Value**: Your actual Supabase URL or service role key
   - **Environment**: Select "Production", "Preview", and "Development" (or as needed)

## Getting Your Supabase Credentials

### NEXT_PUBLIC_SUPABASE_URL
1. Go to your Supabase project dashboard
2. Navigate to Settings → API
3. Copy the "Project URL" value

### SUPABASE_SERVICE_ROLE_KEY
1. In the same Supabase API settings page
2. Copy the "service_role" key (not the anon key)
3. ⚠️ **Important**: This key has admin privileges, keep it secure

## Video File Location

The video file should be stored in your Supabase storage bucket at:
```
project-files/website/vsl/VSL Built To Own.mp4
```

## Testing the Setup

After setting the environment variables:

1. Redeploy your Vercel project
2. Visit your website
3. The video player should load the VSL video from Supabase storage
4. Check the browser console for any errors

## Troubleshooting

### Common Issues

1. **"Failed to generate video URL" error**
   - Check that `SUPABASE_SERVICE_ROLE_KEY` is correct
   - Verify the video file exists at the correct path in Supabase storage

2. **"Video resource not found" error**
   - Ensure the video file is named exactly: `VSL Built To Own.mp4`
   - Check that it's in the `website/vsl/` folder within the `project-files` bucket

3. **CORS errors**
   - The API endpoint includes CORS headers, but if you see CORS issues, check your Supabase storage bucket settings

### Security Notes

- The `SUPABASE_SERVICE_ROLE_KEY` has full admin access to your Supabase project
- Never commit this key to version control
- Only add it to Vercel environment variables
- Consider using Supabase RLS (Row Level Security) policies for additional security

## Video Player Features

The implemented video player includes:
- ✅ Signed URL generation for secure video access
- ✅ Custom play button overlay
- ✅ Loading and error states
- ✅ Responsive design
- ✅ 1.25x default playback speed
- ✅ Click to play/pause functionality
- ✅ Buffering indicators
- ✅ Mobile-optimized interface
