# Files photos and attachments

Open **Administration → Files** for the private file explorer. Folders organize documents independently of record links. Images show thumbnails, while other supported formats retain their own file cards or rows.

![Private file explorer with folder tree and document list](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/files.png)

## Upload and preview

Use the add action, then drop files onto the upload area or click it to select files. Pending files have previews before upload. Use the zoom button beside remove to open a larger preview in a dialog. On supported phones, the native chooser can offer the camera; desktop uses normal file selection.

![Photo dialog with a pending image card, zoom and removal controls](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/photo-upload.png)

The example uses the application logo as a pending demonstration image. Choose the destination storage where offered, check the file list and upload. The server validates file contents, extensions and limits. Supported attachments include JPEG, PNG, WebP, PDF, text and CSV. Unsupported files are rejected. Previewable files can be viewed without deliberately downloading them; other formats retain a download action.

Uploading stores a document before an action associates it. If you later cancel a care action, successfully uploaded documents remain in the library. Removing a pending association does not delete its stored file.

## Organize folders

Use the folder tree to browse, or All files to search across folders. Create nested folders as needed. Different branches can use the same folder name. Moving a file opens a destination chooser that also allows creating a folder. Check the selected parent when names repeat.

## Manage record galleries

Plants, strains and culture locations have photo galleries. Open the record and use the discreet photo button on its primary image. The dialog offers the same upload area, image-library selection and storage choice. The library gallery excludes non-image files and lets you inspect thumbnails before choosing.

A strain has its own gallery. Its plants inherit those photos; a plant gallery combines strain photos with its own. Add plant-specific photos to the plant and shared photos to the strain. Association and primary-photo choices are different from deleting the underlying library document.

## Local and S3 storage

Configure the general default in **Settings → Connections → Storage**. New uploads can choose an available destination per file where supported; there is no separate default per plant. Local files live in private application storage. S3-compatible files remain private and are served through authorized application access.

Changing a default affects future uploads. It does not migrate existing objects, which retain their recorded storage destination. Before changing credentials or deleting a bucket, verify access to the objects already stored there. Back up both the database and file contents.
