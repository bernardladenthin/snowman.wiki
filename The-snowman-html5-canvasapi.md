The snowman-html5-canvasapi is a fast and efficient api for the snowman-php-server.
# Overview
## Features
* load image asynchronous
* restore the natural order by timestamp

## License
[Apache License 2.0](http://www.apache.org/licenses/LICENSE-2.0)

## Requirements
* jquery

# Usage
## Include the api
Include the api in your html page:
```javascript
<script type="text/javascript" src="./snowman-html5-canvasapi-1.0.1.js"></script>
```
May you wish to include a minified file to reduce traffic:
```javascript
<script type="text/javascript" src="./snowman-html5-canvasapi-1.0.1.min.js"></script>
```
## Use the API
1. Create a canvas element for the image in you HTML document. 
```html
<canvas id="myCanvasId"></canvas>
```
2. Get an API instance and register your defined canvas element.
```javascript
<script type="text/javascript">
    var canvas = $("#myCanvasId");
    snowmanHtml5CanvasapiInstance = getSnowmanHtml5Canvasapi();
    snowmanHtml5CanvasapiInstance.setCanvas(canvas);
    snowmanHtml5CanvasapiInstance.initCanvas();
</script>
```
3. You can fetch an image through the api.
```javascript
<script type="text/javascript">
    snowmanHtml5CanvasapiInstance.fetchImage("camera1", "liveview.php","");
</script>
```
## Use an interval to fetch images

```javascript
<script type="text/javascript">
    myInterval = false;
    intervalTime = 1000;

    function liveViewCb() {
        snowmanHtml5CanvasapiInstance.fetchImage("camera1", "liveview.php","");
    }

    function startLiveView() {
        clearInterval(myInterval);
        myInterval = setInterval(liveViewCb, intervalTime);
    }

    function deactivateLiveView() {
        clearInterval(myInterval);
    }
</script>
```
## An Outdated image reaches the api later
If you fetch many images in a short interval, some images reach the client faster, some images slower. Images with a low latency cause problems. The API has a build in mechanism to prevent the view of outdated images. You can call a fetchImage as fast as you want, the api block outdated images. You allways see the newest image in the canvas element.

To block outdated images, the server send two additional HTTP header fields.

| Field name          | Description                   | Example value |
| ------------------- | ----------------------------- | -------------:|
| snowman-timeseconds | POSIX time (seconds)          | 1361041453    |
| snowman-timemillis  | POSIX time (millisecond part) | 388           |

![Visualize receive outdated images](images/outdated-image-number.png)