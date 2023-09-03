# Progress status of the [ACID 1 Test][acid1]
This page contains the progress of the [ACID 1][acid1] test.

## 2023-09-03 (commit [783be88](https://github.com/usadson/retina/commit/783be88a746c3b4b6224c36252f62d5ee4fdf56d))
<img src="https://github.com/usadson/retina/assets/58562158/2a5440a6-5183-44c7-9500-72d9a4bc5fa5"
     alt="Visual image of the ACID 1 test, as shown in the Retina browser."
     width="400"/>
<br>
Form `<input>`s are now supported (the radio buttons), and inline flow wraps better now.


## 2023-08-17 (commit [bd7901b](https://github.com/usadson/retina/commit/bd7901b6720316c985f2f1e8ca5257fce5deb420))
<img src="https://github.com/usadson/retina/assets/58562158/b650c868-57d2-484d-8c5f-f696900a2956"
     alt="Visual image of the ACID 1 test, as shown in the Retina browser."
     width="400"/>
<br>
Some regressions in text fragmentation/anonymous layout, but the text quality is much nicer.


## 2023-07-11 (commit [834e896](https://github.com/usadson/retina/commit/834e8961c383957fe4766be4ab374181d8ec0c02))
<img src="https://github.com/usadson/retina/assets/58562158/eca504af-3d38-4055-8335-23cdb88176cf"
     alt="Visual image of the ACID 1 test, as shown in the Retina browser."
     width="400"/>
<br>
The text color was being passed as RGRA, which makes the color of the text look nicer in this update. I'm currently reworking the layout systems, so unfortunately the whole viewport isn't filled with the background color. Also, pseudo selectors are now supported, making the 🔗 `:link`, or `<a>` appear as blue! 

## 2023-07-09 (commit [ad5b335](https://github.com/usadson/retina/commit/ad5b33537b472247648b66ee9ee7656dd2a6cf7c))
<img src="https://github.com/usadson/retina/assets/58562158/88c8ee41-4708-4d00-a87a-65adae534cc4"
     alt="Visual image of the ACID 1 test, as shown in the Retina browser."
     width="400"/>


## 2023-06-28 (commit [e75bfe4](https://github.com/usadson/retina/commit/e75bfe4355e764274170744a1987f0d10b2d0c70))
<img src="https://github.com/usadson/retina/assets/58562158/0dab4fb8-b9bb-40c8-929a-b219ddfc58ee"
     alt="Visual image of the ACID 1 test, as shown in the Retina browser."
     width="400"/>

## Expected Image (Firefox)
<img src="https://github.com/usadson/retina/assets/58562158/fe6ae7f8-e798-40c1-9bd2-6902566ae5e1"
     alt="Visual image of the ACID 1 test, as shown in the Firefox browser."
     width="400"/>

[acid1]: https://www.w3.org/Style/CSS/Test/CSS1/current/test5526c.htm
