# Privacy memo

## 1. What it does, in plain language

Our app takes in a photo and gives back a copy with every face blurred out, along with a short count of how many faces it found. The original photo is never changed, and if the app doesn't find any faces, it just returns an unchanged copy with a count of zero. The app only finds where faces are in a picture, not who they belong to. To it, every face is just a box, so it has no way of knowing whether a face is mine or anyone else's. Telling people apart would take a completely different system that matches faces against a list of known people, and our project doesn't have one. The app also doesn't save anything on its own. However, it can't stop the person using it from saving the original or blurred photos themselves.

## 2. Where the data came from

The faces we tested on were made by an AI image generator, not taken with a camera, so nobody in this set needed to give consent. The bigger problem is that the generator had to learn what faces look like from real people's photos first. The files never say which generator was used or what it was trained on. A likely example is FFHQ, a set of about 70,000 Flickr photos, but we can't confirm that, and those people most likely never agreed to have their faces used this way. The claim that the images show no real person is probably true for most of them, but it isn't guaranteed. Since no real people were involved in our testing, using this on real people would need its own consent and its own testing.

## 3. What you measured, and what you did not

We tested the detector on 550 faces split into two equal groups by size. It found all 275 close-up faces (100%) but only 19 of 275 small, faraway faces (6.9%). Since our app is a blur tool, a missed face is a face that never gets blurred, so people far from the camera are left unprotected. This is a fair test of the detector because our setup script, not the image generator, decided how big each face was, so size is the only thing we deliberately varied. Skin tone and gender are a different question. Buolamwini and Gebru (2018) found that commercial face analysis systems made far more errors on darker-skinned women than on lighter-skinned men. We could sort our faces by skin tone and get a number, but any gap could come from how the generator drew those faces, so it would not tell us anything about the detector. The size gap comes from our own measurements, and the skin tone and gender gap comes from Buolamwini and Gebru's research, not ours.

## 4. What you would want in place before this ran on real people

Only trained staff with a login can turn it on. Blurred photos go back only to the person who uploaded them. Originals are deleted as soon as the blurred copy is made, and blurred copies after 24 hours unless the uploader saves them. Since it misses most faraway faces, a person checks every photo before it is shared, and any photo with people in the background gets fully blurred. Complaints go to a named privacy contact through an email listed on the upload page.
