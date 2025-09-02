# Lab 1: Task Squirrels

**Author:** Juan-Esteban Valencia  
**Z-Number:** 23688169 

## Overview
Task Squirrels is an iOS app designed for parents to assign and track chores for their children.  
Users can create tasks, attach photos as proof of completion, and view where photos were taken on an interactive map.

---

## Features
- Add new tasks with title and description.
- Attach photos from the photo library.
- Display the location where the photo was taken using MapKit.
- Custom map annotation with the attached photo.
- View attached photo in a separate screen.

---

## Implementation Steps
1. **Photo Library Access**
   - Implemented `PHPickerViewController` to allow image selection.
   - Added `NSPhotoLibraryUsageDescription` to `Info.plist` to request user authorization.

2. **Image Selection**
   - Configured picker to allow a single image selection.
   - Retrieved location metadata from selected images using `PHAsset`.

3. **UI Updates**
   - Updated task details to reflect photo attachment status.
   - Displayed map region centered on the photo's coordinates.

4. **MapKit Integration**
   - Implemented `MKMapView` to display image location.
   - Added custom annotation view to replace default pin with the selected image.

5. **Photo Viewer**
   - Added "View Photo" button to display the attached photo in a separate `PhotoViewController`.
  

## GIF Showing Implementation and it Functioning  

![Task Squirrels Demo](demo.gif)

---

## Project Setup
1. Clone the repository:
   ```bash
   [git clone [repository-link]](https://github.com/FAU-Fall2025-iOS-Mobile-App/lab-1-Sevanode.git)
