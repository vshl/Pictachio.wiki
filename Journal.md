# Journal entries for Pictachio android project

### Week 1: 9/24/15

* Worked on the tutorials: Fragments, List, Navigation Drawer and TabLayout.
* Created a new android studio project for Pictachio and committed to Github.
* Created Main activity within the project.
* Currently reading up the documentation on implementing the Toolbar and Navigation Drawer for the Main activity. I read up on the difference between the ActionBar and Toolbar. The recommended design pattern is the to implement the toolbar which is new to Lollipop.

### Week 2: 10/01/15
* Worked on the tutorials: Camera, File storage.
* Reimplemented the navigation drawer from ground up. Implemented menu for the drawer.
* Implemented FAB (floating action button) to call camera.
* Implemented intent on the FAB to launch the camera.
* Coming week, plan is to read, understand and implement the Picasso library to load images from the storage.

### Week 3: 10/08/15
* Fully integrated camera.
* Camera takes photos and saves file in the camera roll directory.
* After taking photo, camera returns to the main activity.
* Laying groundwork for the gallery grid (needs lot of work).

### Week 4: 10/15/15
* Added gallery fragment.
* Integrated fragments in the navigation view.
* Currently working on loading images from the external storage using CursorLoader.

### Week 5: 10/22/15
* Continued working on the gallery grid.
* Created an Adapter to bind images to the view.
* Imported Ion Library to crop the image.
* Populated GridView with images from SD card.

### Week 6: 10/29/15
* New launcher icon.
* Added RecyclerView to replace GridView.
* Added new DetailActivity for full view images.
* Coming week is to integrate/convert the Array adapter to the RecyclerView.

### Week 7: 11/05/15
* Implemented RecyclerView.
* Reimplemented the ImageAdapter in a RecyclerView ViewHolder.

### Week 8: 11/12/15
* Images now load in the RecyclerView.
* Tapping on individual images loads the image in its own activity.
* Started working on Chromecast implementation.

### Week 9: 11/19/15
* Chromecast implementation still in progress.
* Had trouble hacking through creating a local server to serve the images to a cast clients.

## Week 10: 11/26/15
* Continue to work on Chromecast implementation
* Got videos to load in a separate fragment

## Week 11: 12/3/15
* Implemented DeepZoom for individual images in the Detail Activity
* Dropped plan to implement Chromecast features owing to shortage of time.
* Plan to refine the app.

## Week 12: 12/10/15
* Week of finals

## Week 13: 12/17/15
* Continued working on refinements and bug fixes
* Fixed the app stutter and improved performance
* Final week of polish done to the app.