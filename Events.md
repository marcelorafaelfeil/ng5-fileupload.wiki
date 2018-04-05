# Events
The service FileUpload, has some methods to control the feedback of some actions executed, through observables.

## onComplete
This method, just is called when the request that send the files to end-point, is finished with success. Therefore, you can defined a behavior after execution is finished.

```
this.filSer.onComplete$.subscribe((response: DpbResponse) => {
});
```

Note that onComplete method, returns DpbReponse. See the properties of this type:
```
export interface DpbResponse {
	type: HttpEventType;
	complete: boolean;
	percent: number;
	response: any
}
```

How the method onComplete is just to return if the request is finished or not, the only ones properties that we will use, are *complete* and *response*.