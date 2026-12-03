# Vintage Electronic Pinball

A complete static game, ready for GitHub Pages. No installation, build command, API key, or ChatGPT login is required to play the published game.

## Publish on GitHub Pages

1. Create a new **public** repository on GitHub. Suggested name: `pinball`.
2. Extract this ZIP on your computer or in the Files app on your iPad.
3. Open the repository and choose **Add file → Upload files**. Upload the extracted files, including all the PNG images, CSS, JavaScript, manifest, and `index.html`. Put them directly in the repository's main level, not inside an extra folder. Upload the files, not the ZIP itself.
4. Choose **Commit changes**.
5. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then **main** and **/ (root)**. Select **Save**.
6. Wait for GitHub to finish publishing. Open the website link shown in **Settings → Pages**. Use that website link to play or share the game.

If uploading from a device hides `.nojekyll`, the game still works without that empty file.

## Phone Home Screen icon

The icon is included and connected automatically. On iPhone or iPad, open the published GitHub Pages website in Safari, choose **Share → Add to Home Screen**, and name it Pinball. Re-add an older shortcut if it still displays its previous icon.

For a Windows website shortcut, save `Pinball.ico` to a permanent folder, right-click the shortcut, open **Properties → Change Icon**, and select it.

## Playing

- The game always opens in **Classic Cabinet**.
- Choose **Compact · Phone** under **Play Style** for the large playfield.
- Hold the left and right flipper pads, or use the keyboard's left and right arrows.
- Hold and release the central **Launch** button or Space to launch a ball.
- Choose **New Game** to start again, **Pause** to pause/resume, and **Sound** to switch audio on or off. Keyboard shortcut: P pauses.
- Audio begins after interacting with the game, according to your browser's playback rules.

## High scores

High scores save automatically in the browser on that device, using `tigerPinballHigh`. They are shared between the two play styles. They are not synchronized between browsers or devices. Private browsing, clearing website data, or changing web addresses can remove or separate stored scores.

Your previous ChatGPT-hosted score does not transfer automatically to GitHub Pages because it is a different website address. The existing hosted game and its saved score are not changed by this package.

## Files

Keep all game files together. `index.html` opens the game, `pinball.js` contains its logic, `pinball.css` provides styling, and `toy.png` and `walnut.png` provide the artwork. Icon files and `manifest.webmanifest` support browser and Home Screen icons. The ZIP contains the game files directly, ready for the repository root.

No service worker is included, so game updates load normally when you refresh the website. A network connection is required to load the published game; offline installation is not provided.
