# Integration
After followed the installation, the next step is integrate the component in your project.

For a basic integration, is just necessary call `fielupload` in your template file. Follow it:
```
<fileupload></fileupload>
```
With this tags, the component will appear on page with available features: Drag n' drop and explorer window to select files.

## FileUploadComponent
You can call the component of FileUpload within other file angular component for have access of all methods available in it component. For it, you need call the FileUpload in your angular component:
```
import { FileUploadComponent } from 'ng5-fileupload';
export class AppComponent implements OnInit {
	@ViewChild(FileUploadComponent)
	private _fileUploadCmp: FileUploadComponent;
	...
}
```