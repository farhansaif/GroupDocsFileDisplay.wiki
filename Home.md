### Problem Statement
To develop a web application software for users, which will display documents of various formats, without installing any software eg. MS Word etc.

### GroupDocs.Viewer for .NET Library
I have used GroupDocs Viewer Library to display documents. It is a powerful document viewer component that allows you to display over 50 document formats in your web .NET application. The viewer can both rasterize documents and convert them to SVG+HTML+CSS, delivering true-text high-fidelity rendering.

Supported file formats include: Microsoft Office/Visio/Project/Outlook documents, PDFs, AutoCAD, image files (TIFF, JPG, BMP, GIF, TIFF, etc.) and more. 

### Why Server Side Programming?
The GroupDocs Viewer is a client side component, and displays the document based on the document name provided to it. So the same document is displayed each time the page containing the Viewer is loaded. If user wants to display another document, then the document name needs to be changed manually in the client code. To overcome this issue, I have used server side programming to dynamically load the documents based on user selection.

The user uploads a document that is saved by the server side code in the local repository (Root Starage), and then displays it by using the GroupDocs Viewer component on the Client Side.

### Technical Details

I have build this application using .Net Framework 4.0 & MVC 4.

#### Configuration Steps

- Set the Root storage path (to store and retrieve uploaded documents) in Global.asax file.  

```
Viewer.SetRootStoragePath(Server.MapPath("~/{ FolderName }/"));
```

Groupdocs.Web.UI Namespace contains the Viewer class.

- Insert the following code in the Head Section of _Layout.cshtml file. 

```
@Html.CreateViewerScriptLoadBlock().LoadJquery().LoadJqueryUi()
```

#### Client Side Code To Display Document
Insert the following code snippet in the Razor View, which uses FileName (received from Controller on Server Side) and DivId to display the File. 
   
``` 
   - @(Html.ViewerClientCode()

   - .TargetElementSelector("{**#DivId**}")

   - .FilePath(**FileName**)

   - .ZoomToFitWidth(true)

   - .Width(1200)

   - .Height(900)

   - .ShowThumbnails(false)

   - .DownloadPdfFileIfPossible()

   - .PreloadPagesCount(1)

   - .UseHtmlBasedEngine())

```