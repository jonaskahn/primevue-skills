# PrimeVue Media, Upload, And Rich Content

## Image, Gallery, Galleria

```vue
<Image src="/photo.jpg" alt="Profile photo" width="250" preview />

<Galleria :value="images" :responsiveOptions="responsiveOptions" :numVisible="5" circular>
  <template #item="{ item }"><img :src="item.itemImageSrc" :alt="item.alt" /></template>
  <template #thumbnail="{ item }"><img :src="item.thumbnailImageSrc" :alt="item.alt" /></template>
</Galleria>
```

Use `Image` for a single image with preview. Use `Galleria`/`Gallery` for multi-image browsing. Always provide `alt` text unless the image is decorative.

## Compare / ImageCompare

```vue
<ImageCompare class="shadow-lg rounded">
  <template #left><img src="/before.jpg" alt="Before" /></template>
  <template #right><img src="/after.jpg" alt="After" /></template>
</ImageCompare>
```

Use for before/after comparisons. `Compare` and `ImageCompare` naming depends on the installed PrimeVue version.

## Carousel

```vue
<Carousel :value="products" :numVisible="3" :numScroll="1" circular :autoplayInterval="3000">
  <template #item="{ data }">
    <Card><template #content>{{ data.name }}</template></Card>
  </template>
</Carousel>
```

Configure `responsiveOptions` for mobile; avoid autoplay for critical content unless users can pause it.

## FileUpload

```vue
<FileUpload name="files[]" url="/api/upload" multiple accept="image/*" :maxFileSize="1000000"
  @upload="onUpload" />

<FileUpload mode="basic" name="file" url="/api/upload" chooseLabel="Upload" auto />
```

Use `customUpload` and `@uploader` when uploading through your own API client or presigned URLs.

```vue
<FileUpload customUpload multiple @uploader="uploadFiles" />
```

## Avatar

```vue
<Avatar label="JD" shape="circle" size="large" />
<Avatar image="/user.jpg" shape="circle" />
<AvatarGroup><Avatar label="A" /><Avatar label="B" /></AvatarGroup>
```

## Editor

```vue
<Editor v-model="html" editorStyle="height: 240px" />
```

Editor wraps Quill. Install and configure Quill-compatible CSS/assets if your bundler does not include them automatically. Sanitize HTML on the server before rendering user-generated content.

## Chart

```vue
<Chart type="line" :data="chartData" :options="chartOptions" />
```

Chart wraps Chart.js. Install `chart.js`, register any required Chart.js controllers/plugins for your version, and pass regular Chart.js `data` and `options` objects.

Docs: https://primevue.dev/image | https://primevue.dev/fileupload | https://primevue.dev/editor | https://primevue.dev/chart
