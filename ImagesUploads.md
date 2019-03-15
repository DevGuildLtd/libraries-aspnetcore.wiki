# Images upload services

Provides an infrastructure that allows users to upload images. This includes **UploadedImage** model class and **IImageUploadService** service.

## Related packages

- DevGuild.AspNetCore.Services.Uploads.Images

## Model

Every uploaded image is represented by an instance of **UploadedImage** class, that contains following properties:

- **Id** - unique identifier of the image.
- **OriginalName** - name of the original image file.
- **Configuration** - name of uploaded image configuration.
- **ConfigurationVersion** - version of uploaded image configuration. Can be used to update outdated images on configuration changes.
- **Container** - name of the storage container used to store uploaded image files.
- **ContainerPrefix** - prefix to image files paths within the storage container.
- **ReferenceCount** - number of entities that references this image (not used at the moment).
- **ReferenceCountLastUpdated** - last time the reference count was updated.

For each uploaded image, multiple variations can be stored. This allows having multiple versions with different resolutions, quality, formats, etc.

Every uploaded image variation is represented by an instance of **UploadedImageVariation** class, that contains following properties:

- **Id** - identifier of the variation.
- **Extension** - file extension of the variation image file.

Additionally, every uploaded image provides an ability to store custom data as a set of key-value pairs.

## Referencing uploaded images

To use uploaded images within your domain model, you can just reference **UploadedImage** as any other entity:

```csharp
public class Customer
{
    public Guid Id { get; set; }

    public String Name { get; set; }

    public Guid PhotoId { get; set; }

    public UploadedImage Photo { get; set; }
}
```

## Adding and configuring services

Images upload service references are added and configured in **ConfigureServices** method of the **Startup** class:

```csharp
services.AddImageUpload("/img/placeholder.png")
    .AddConfiguration("ProductImage", 1, image => image
        .Container("Images", "ProductImage")
        .AllowedFormats("jpg", "jpeg", "png")
        .Variation("800x800", variation => variation.Scale(scale => scale.WidthAndHeight(800, 800)))
        .Variation("200x200", variation => variation.Scale(scale => scale.WidthAndHeight(200, 200)))
        .Variation("100x100", variation => variation.Scale(scale => scale.WidthAndHeight(100, 100))))
    .AddConfiguration("CustomerPhoto", 1, image => image
        .Container("Images", "CustomerPhoto")
        .AllowedFormats("jpg", "jpeg")
        .Variation("800x800", variation => variation.Scale(scale => scale.WidthAndHeight(800, 800)))
        .Variation("400x400", variation => variation.Scale(scale => scale.WidthAndHeight(400, 400)))
        .Variation("200x200", variation => variation.Scale(scale => scale.WidthAndHeight(200, 200))));
```

In this example:

- Placeholder image, that is used when no image is available, is set to **/img/placeholder.png**.
- Two configurations are added: **ProductImage** and **CustomerPhoto**, both at version 1.
- For **ProductImage** configuration:
  - **Images** storage container is used with **ProductImage** as prefix.
  - jpg, jpeg and png images are allowed.
  - Three variations of image are stored: **800x800** scaled to 800 x 800, **200x200** scaled to 200 x 200, **100x100** scaled to 100 x 100. They will have following paths within storage container **Images**:
    - **ProductImage/800x800/00000000-0000-0000-0000-000000000000.jpg**
    - **ProductImage/200x200/00000000-0000-0000-0000-000000000000.jpg**
    - **ProductImage/100x100/00000000-0000-0000-0000-000000000000.jpg**
- For **CustomerPhoto** configuration:
  - **Images** storage container is used with **CustomerPhoto** as prefix.
  - jpg and jpeg images are allowed.
  - Three variations of image are stored: **800x800** scaled to 800 x 800, **400x400** scaled to 400 x 400, **200x200** scaled to 200 x 200. They will have following paths within storage container **Images**:
    - **CustomerPhoto/800x800/00000000-0000-0000-0000-000000000000.jpg**
    - **CustomerPhoto/400x400/00000000-0000-0000-0000-000000000000.jpg**
    - **CustomerPhoto/200x200/00000000-0000-0000-0000-000000000000.jpg**

In addition to adding and configuring services, **UploadedImage** class should be registered within the repository. If EntityFramework is used, you just need to add **DbSet\<UploadedImage\> UploadedImages { get; set; }** to the application DbContext.

## Creating uploaded images

To create uploaded image, you can use method **CreateUploadedImageAsync** of **IImageUploadService**:

```csharp
public async Task Example1(IImageUploadService imageUploadService, String imageFileName, Stream imageStream)
{
    var uploadedResult = await imageUploadService.CreateUploadedImageAsync("ProductImage", imageFileName, imageStream);
    if (uploadedResult.Succeeded)
    {
        // Image is successfully processed and resulting UploadedImage is available in uploadedResult.Image property.
    }
    else
    {
        // Image processing failed and error code is available in uploadedResult.ErrorCode property.
    }
}
```

## Using uploaded images

To render uploaded image within a web page you can use provided tag helpers:

**Rendering using instance of UploadedImage:**

```html
<img uploaded-ref="@customer.Photo" uploaded-variation="400x400" alt="@customer.Name" />
```

**Rendering using identifier of UploadedImage:**

```html
<img uploaded-id="@customer.PhotoId" uploaded-variation="400x400" alt="@customer.Name" />
```

Alternatively, you can get URL of the uploaded image using **GetImageUrlAsync** method of **IImageUploadService** service.