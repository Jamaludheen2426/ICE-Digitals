# Image Replacement Guide - ICE Digitals

## 📷 How to Replace Images with Your Own Photos

### 🎯 **Artist Photos (3 Artists)**

Replace these in `index.html`:

1. **Isac (Artist 1)**: 
   - Current: `https://cdn.pixabay.com/photo/2016/03/23/04/01/woman-1274056_640.jpg`
   - Replace with: Your professional photo of Isac
   - Recommended size: 400x500px

2. **Mano (Artist 2)**:
   - Current: `https://cdn.pixabay.com/photo/2019/02/11/20/20/woman-3990680_640.jpg`
   - Replace with: Your professional photo of Mano
   - Recommended size: 400x500px

3. **Thomas (Artist 3)**:
   - Current: `https://cdn.pixabay.com/photo/2018/02/08/22/27/flower-3140492_640.jpg`
   - Replace with: Your professional photo of Thomas
   - Recommended size: 400x500px

### 🎨 **Portfolio Images**

Replace these working Pixabay images with your wedding photos:

1. **Wedding Ceremony**: `https://cdn.pixabay.com/photo/2016/03/27/07/08/man-1282232_640.jpg`
2. **Couple Portrait**: `https://cdn.pixabay.com/photo/2017/09/22/17/54/wedding-2774187_640.jpg`
3. **Wedding Rings**: `https://cdn.pixabay.com/photo/2020/01/07/23/21/wedding-rings-4749383_640.jpg`
4. **Bride & Groom**: `https://cdn.pixabay.com/photo/2016/03/23/08/15/love-1274637_640.jpg`

**Recommended portfolio image sizes**: 800x600px for consistency

### 🔄 **How to Replace Images:**

#### Option 1: Upload your images to the images folder
1. Put your photos in the `images/` folder
2. Update the `src` attributes in `index.html`
   ```html
   <!-- Change from: -->
   <img src="https://cdn.pixabay.com/photo/...">
   
   <!-- To: -->
   <img src="images/your-photo.jpg">
   ```

#### Option 2: Use your own image hosting
1. Upload images to your preferred service (Google Drive, Dropbox, etc.)
2. Get the direct image URLs
3. Replace the current URLs in `index.html`

### 📋 **Current Working Images Summary:**

✅ **These images are working and loading properly:**
- Artist photos (3) - using Pixabay
- Wedding rings - using Pixabay
- Bride & groom couple photo - using Pixabay
- Wedding ceremony - using Pixabay

⚠️ **Some portfolio images still use Unsplash** (may load slower):
- Reception dance
- Wedding kiss
- Bridal bouquet
- Wedding reception
- Wedding portrait

### 💡 **Pro Tips:**
1. **Image sizes**: Keep consistent aspect ratios for better layout
2. **File names**: Use descriptive names like `isac-portrait.jpg`, `mano-headshot.jpg`
3. **Optimization**: Compress images to keep loading speeds fast
4. **Format**: Use JPG for photos, PNG for graphics with transparency
5. **Backup**: Keep original high-resolution files separate

### 🎯 **Artist Pricing Structure:**

Current pricing in the website:
- **Isac**: Starting from $2,200 (Classic & Timeless Photography)
- **Mano**: Starting from $2,800 (Artistic & Contemporary Style)  
- **Thomas**: Starting from $3,500 (Luxury & Editorial Photography)

You can update these prices in the HTML by changing the `<span>` values in each artist card.

---

## 🚀 **Quick Start Steps:**

1. **Gather your photos** (3 artist headshots + portfolio images)
2. **Resize/optimize** them for web
3. **Upload to `images/` folder** or your preferred hosting
4. **Edit `index.html`** to update the image URLs
5. **Test the website** to ensure all images load properly

**Your professional wedding photography website is ready to showcase your amazing work!**
