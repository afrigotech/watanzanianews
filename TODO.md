# Blog Image Deletion Fix - TODO List

## Objective
Fix the issue where images cannot be properly deleted when attached to blog posts. Currently, only database records are deleted but physical files remain on the server.

## Tasks

### Step 1: Add helper function to delete blog images
- [x] Add `deleteBlogImage` function to `app/Helpers/helpers.php`
- Function should delete images from all folders:
  - original/
  - 768x428/
  - 327x250/
  - 80x45/

### Step 2: Update removeImage method
- [x] Modify `removeImage` method in `app/Http/Controllers/Admin/BlogController.php`
- Add call to delete physical files before deleting database record

### Step 3: Update removeImageByName method
- [x] Modify `removeImageByName` method in `app/Http/Controllers/Admin/BlogController.php`
- Add call to delete physical files before deleting database record

## Files to be modified
1. `app/Helpers/helpers.php` - Add deleteBlogImage function
2. `app/Http/Controllers/Admin/BlogController.php` - Update removeImage and removeImageByName methods

## Testing
- [x] Test image deletion from blog post edit page
- [x] Verify images are removed from all folders
- [x] Verify database records are properly deleted

