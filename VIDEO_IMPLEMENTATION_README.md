# Video Implementation for [PROJECT_NAME] Website

This document describes the video player implementation that allows the HTML website to display videos stored in Supabase storage.

## Overview

The implementation consists of:
1. **API Endpoint** (`/api/video.js`) - Generates signed URLs for videos stored in Supabase
2. **Video Player Component** (`/js/video-player.js`) - JavaScript class for video playback
3. **HTML Integration** - Video player embedded in the hero section

## File Structure

```
bluecraft-leads-website/
├── api/
│   └── video.js                 # API endpoint for video URLs
├── js/
│   └── video-player.js          # Video player JavaScript class
├── index.html                   # Main website with video player
├── package.json                 # Dependencies (Supabase client)
├── vercel.json                  # Vercel configuration
└── VERCEL_ENV_SETUP.md          # Environment variables guide
```

## How It Works

### 1. Video Storage
- Videos are stored in Supabase storage bucket: `project-files`
- Video path: `website/vsl/VSL Built To Own.mp4`
- Uses signed URLs for secure access (1-hour expiry)

### 2. API Endpoint
- **URL**: `/api/video?resourceId=vsl-built-to-own`
- **Method**: GET
- **Response**: JSON with signed video URL
- **Security**: Uses Supabase service role key for signed URL generation

### 3. Video Player
- **Class**: `VideoPlayer`
- **Features**: 
  - Custom play button overlay
  - Loading states
  - Error handling
  - Responsive design
  - 1.25x default playback speed
  - Click to play/pause

### 4. Integration
- Video player is embedded in the hero section
- Automatically loads the VSL video on page load
- Styled to match the website design

## Usage

### Basic Implementation
```javascript
// Initialize video player
const videoPlayer = new VideoPlayer('container-id', {
    autoplay: false,
    controls: true,
    muted: false,
    loop: false,
    showPlayButton: true
});

// Load video
videoPlayer.loadVideo('vsl-built-to-own');
```

### Configuration Options
- `autoplay`: Auto-play video (default: false)
- `controls`: Show video controls (default: true)
- `muted`: Start muted (default: false)
- `loop`: Loop video (default: false)
- `showPlayButton`: Show custom play button (default: true)

## Environment Variables Required

Set these in your Vercel project:
```
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
```

## Video Resources

Currently configured video resources:
- `vsl-built-to-own`: "VSL Built To Own.mp4"

To add more videos:
1. Upload to Supabase storage: `project-files/website/vsl/`
2. Add entry to `VIDEO_RESOURCES` in `/api/video.js`
3. Use the resource ID in your video player

## Browser Support

- Modern browsers with HTML5 video support
- Mobile responsive design
- Fallback for unsupported browsers

## Security Features

- Signed URLs with 1-hour expiry
- CORS headers for cross-origin requests
- No direct file access (all through API)
- Service role key kept secure in environment variables

## Performance

- Lazy loading of video content
- Optimized for mobile devices
- Efficient signed URL generation
- Minimal JavaScript footprint

## Troubleshooting

### Common Issues

1. **Video not loading**
   - Check environment variables are set
   - Verify video file exists in Supabase storage
   - Check browser console for errors

2. **CORS errors**
   - API includes CORS headers
   - Check Supabase storage bucket settings

3. **Signed URL errors**
   - Verify `SUPABASE_SERVICE_ROLE_KEY` is correct
   - Check file path in Supabase storage

### Debug Mode

Enable debug logging by opening browser console. The video player logs:
- Loading states
- Error messages
- API responses

## Future Enhancements

Potential improvements:
- Video analytics tracking
- Multiple video support
- Playlist functionality
- Custom video controls
- Video thumbnails
- Progress tracking
