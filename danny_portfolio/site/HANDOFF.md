# Danny Bernard portfolio: handoff

## Run
In this folder: `python3 -m http.server`, then open http://localhost:8000

## Structure
- index.html: the whole site (CSS, JS, all pages). Hash routes: #home, #work, #vka, #howdy, #cmda, #taei, #guidance, #social, #logo, #pinktober, #womensday, #motion, #3d
- images/: recognition.jpg, character.glb (three.js Xbot), plus project images
- Image names: <project>.jpg for a cover, <project>-1.jpg to -4.jpg inside pages
- Loads from the internet: three.js r128, GLTFLoader, Google Fonts

## Design rules
- Deep purple palette, always dark
- Sora everywhere; Caveat only for the name headline
- No invented results, colours, fonts or client facts
- No sunglasses, beard or earring on the character

## Open items
- Character is a plain mannequin in a T-pose. Replace images/character.glb with a realistic model
- Click changes the speech bubble but there is no wave animation
- Project images are missing
- Visual System is empty for CMDA, Social posters, Logo, Pinktober, Women's Day, Motion, 3D
- "To add" boxes remain on some non-UI/UX pages
- Before publishing: client permission (VKA, TAEI), Xbot licence, phone number visibility, "only UI designer" claim
