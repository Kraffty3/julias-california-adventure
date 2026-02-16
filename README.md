# Julia's California Adventure Website 🌞

A fun, personal website for Julia to share her California adventures with friends and teachers back in Larchmont, New York!

## Setup Instructions

### 1. Photos - Already Added! ✅

All 20 photos are already in the `images/` folder with their original filenames. No renaming needed! The website uses the actual photo filenames from your camera/phone.

See `PHOTO-GUIDE.md` for a complete list of which photos are used where.

### 2. Fill in Julia's Messages

Open `index.html` and find the sections marked with `[Julia will write...]`. Replace these with Julia's own words! Look for:

- **Messages to teachers and classmates** (already have placeholder text - you can edit these)
- **My School section** - What's the same and different about school?
- **Things I Miss** - What does Julia miss about New York?
- **Cool Things About California** - Fun facts Julia has learned
- **Adventure descriptions** - A sentence or two about each adventure

### 3. Add New Adventures (Easy!)

To add a new adventure later (like a trip to the aquarium or Yosemite):

1. In `index.html`, find the adventure tabs section (around line 615)
2. Add a new button in the `adventure-tabs` div:
```html
<button class="adventure-tab-btn" onclick="openAdventure(event, 'aquarium')">🐠 Aquarium</button>
```
3. Add a new content div below the existing adventures:
```html
<div id="aquarium" class="adventure-content">
    <p class="adventure-description">Julia's description here</p>
    <div class="photo-grid">
        <div class="photo-item">
            <img src="images/YOUR-PHOTO.jpeg" alt="Description">
            <p class="caption">Your caption here</p>
        </div>
        <!-- Add more photos -->
    </div>
</div>
```
4. Add your new photos to the `images/` folder (keep original filenames)

### 4. View Locally

Simply double-click `index.html` to open it in your web browser and see how it looks!

### 5. Deploy to GitHub Pages

1. Create a new repository on GitHub called `julias-california-adventure`
2. Upload all files (index.html, images folder, README.md)
3. Go to Settings → Pages
4. Under "Source", select "main" branch
5. Save and wait a few minutes
6. Your site will be live at: `https://[your-username].github.io/julias-california-adventure/`

**Alternative (Easier):** Use Netlify
1. Go to netlify.com
2. Drag and drop your entire folder
3. Get an instant shareable link!

## Customization Tips

### Change Colors
All colors are defined at the top of the `<style>` section in `index.html`. Look for:
```css
:root {
    --golden: #FFB84D;
    --sunset-orange: #FF6B35;
    /* etc... */
}
```

Change the hex codes to customize the color scheme!

### Update Questions
Find the "Questions for You!" section and edit the question bubbles:
```html
<div class="question-bubble">Your question here?</div>
```

### Change the Date
Update the footer date to match when you're sharing this:
```html
<p class="date">- Julia, February 2025</p>
```

## File Structure
```
julias-california-adventure/
├── index.html          # Main website file
├── images/            # All photos go here
│   ├── ferry-terminal.jpg
│   ├── trolley.jpg
│   └── ... (all other photos)
└── README.md          # This file!
```

## Need Help?

- **Photos not showing?** Make sure filenames in `index.html` match exactly (including `.jpg` extension)
- **Website looks broken?** Make sure you didn't accidentally delete any HTML tags
- **Want to change something?** Look for the section title in `index.html` and edit the text!

---

Made with ☀️ for Julia's California adventure!
