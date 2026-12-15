# Files, photos and attachments

- **I want to add a picture to a plant, strain, or location.** [Open its gallery](#manage-record-galleries).
- **I want to attach a receipt or a photo to a specific action.** Open **Attachments** in the action dialog and [upload the file](#upload-and-preview).
- **I want to find a file I already added.** Open **Administration → Files**. Use **All files** to search across folders.

![Private file explorer with folder tree and document list](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/files.png)

## Upload and preview

1. Choose the add action. Drop files onto the upload area or click it to browse. A phone may offer its camera.
2. Check each preview. Use the magnifying glass to enlarge a file or the remove button to take it out of the pending list.
3. Keep the default storage unless you need another destination. Upload the files, then save the action or record you’re attaching them to.

![Photo dialog with a pending image card, zoom and removal controls](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/photo-upload.png)

Supported attachments include JPEG, PNG, WebP, PDF, text, and CSV. Open a file to preview it where supported. Other formats may need a download.

Once an upload finishes, the file is in the library. Canceling an action or removing the link leaves the uploaded file there.

## Organize folders

On a phone, expand the folder list to change folders. Tap a file to preview it. Open its **…** menu to download it or, if you have edit access, move it or edit its details.

Use the folder tree to browse, or All files to search across folders. Create nested folders as needed. Different branches can use the same folder name. Moving a file opens a destination chooser that also allows creating a folder. Check the selected parent when names repeat.

## Manage record galleries

1. Open a record. Choose the photo button on its main image or placeholder.
2. Choose an existing picture from the library thumbnails or upload a new one. The picker only shows images, so PDFs and other documents won’t appear here.
3. Check the gallery and choose the primary image you want on the card.

**Where should I put a photo?** Add it to the strain if all its plants should show it. Add it to the plant if it belongs to that individual. The plant gallery shows both sets of photos. A site, room, or zone can have its own photos too.

The gallery opens on the cover photo. Thumbnails show the date each file was added, newest first. Undated photos appear last. Choose **More photos** to include earlier uploads.

To see changes over time, choose **Compare** when at least two photos are available. Pick the **Before** and **After** photos. Drag the divider or focus it and use the arrow keys. You can compare previews without downloading the original files or changing the cover.

## Local and S3 storage

Configure the general default in **Settings → Connections → Storage**. New uploads can choose an available destination per file where supported; there is no separate default per plant. Local files live in private application storage. S3-compatible files remain private and are served through authorized application access.

Changing a default affects future uploads. It does not migrate existing objects, which retain their recorded storage destination. Before changing credentials or deleting a bucket, verify access to the objects already stored there. Back up both the database and file contents.

## Recover an empty folder or custom maintenance type

Open **Files → Recycle bin**. Choose **Restore** beside the item. If the original parent folder was removed, restore it first. If the name is already in use, rename the conflicting item before retrying.

Folder owners and administrators can recover empty folders. Users who manage plants can recover custom maintenance types. Only eligible deletions made after this feature was installed are listed. Permanent deletion of hardware, channels and other records is unchanged.
