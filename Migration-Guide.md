# 0.6.0 → 0.7.0

In dash-uploader 0.7.0, the multifile upload functionality has been fixed. The underlying technology was changed to [flow.js](https://github.com/flowjs/flow.js/) (from resumable.js). 

## Callbacks

- This is a backwards incompatible change.
- Previously (0.3.0 to 0.6.0) the callback syntax was

```python
import dash_html_components as html
import dash_uploader as du

@du.callback(
    output=Output('callback-output', 'children'),
    id='dash-uploader',
)
def get_a_list(filenames): # <------- OLD: list of filenames
    return html.Ul([html.Li(filenames)])
```

And now it is
```python
import dash_html_components as html
import dash_uploader as du

@du.callback(
    output=Output("callback-output", "children"),
    id="dash-uploader",
)
def callback_on_completion(status: du.UploadStatus):
    return html.Ul([html.Li(str(x)) for x in status.uploaded_files])


```

The `du.UploadStatus` object has following attributes:

- `status.latest_file` (pathlib.Path): The full file path to the file that has been latest uploaded
- `status.uploaded_files` (list of pathlib.Path): The list of full file paths to all of the uploaded files. (uploaded in this session)
- `status.is_completed` (bool): True if all the files have been uploaded
- `status.n_uploaded` (int): The number of files already uploaded in this session
- `status.n_total` (int): The number of files to be uploaded.
- `status.uploaded_size_mb` (float):  Size of files uploaded in Megabytes
- `status.total_size_mb` (float):  Total size of files to be uploaded in Megabytes
- `status.upload_id` (str or None): The upload id used in the upload process, if any.
- `status.progress` (float): From 0 to 1, indicating the current upload progress of all files. From `flow.progress()`. Todo: Is this calculated based on amount of files or total file size?


## Other
- Changed the CSS class of the component to be `dash-uploader-completed`, instead of `dash-uploader-complete`, when upload is completed.


