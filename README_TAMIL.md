# AI PHOTO WORLD — Android project

இந்த project-ஐ GitHub repository-க்கு upload செய்து GitHub Actions மூலம் Debug APK உருவாக்கலாம்.

## GitHub-ல் APK உருவாக்குவது
1. GitHub-ல் புதிய repository உருவாக்கவும்.
2. இந்த ZIP-இல் உள்ள கோப்புகளை repository root-ல் upload செய்யவும்.
3. `Actions` tab திறக்கவும்.
4. `Build Android APK` workflow-ஐ இயக்கவும் (அல்லது push செய்தவுடன் தானாக இயங்கும்).
5. முடிந்ததும் workflow run → Artifacts → `AI-PHOTO-WORLD-debug-apk` download செய்யவும்.

## இப்போது செயல்படும் வசதிகள்
- Android Photo Picker மூலம் படம் தேர்வு
- Preview
- Brightness / Contrast / Saturation adjustment
- Original / Mono / Warm filter
- Undo (முந்தைய slider நிலை)
- PNG export; Android MediaStore மூலம் Gallery / Photos-ல் சேமிப்பு
- Export செய்ததும் MediaStore scan தேவையில்லாமல் Gallery-க்கு பதிவு

## முக்கிய வரம்பு
AI background removal, hairstyle/dress replacement, generative background, Anime/3D conversion ஆகியவை உண்மையான AI model அல்லது backend API தேவைப்படும். இந்த starter-ல் அவற்றுக்கான UI/placeholder மட்டுமே உள்ளது; API key அல்லது AI server இணைக்காமல் அவை உண்மையான மாற்றத்தைச் செய்யாது. API key-ஐ GitHub code-ல் hardcode செய்ய வேண்டாம்; GitHub Secrets / secure backend பயன்படுத்தவும்.

## Build
GitHub Actions workflow பயன்படுத்தவும். Local Android build-க்கு JDK 17 மற்றும் Android SDK தேவை.
