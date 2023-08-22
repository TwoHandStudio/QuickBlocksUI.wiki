# Default Slider

A simple slider that changes the photo every 20 seconds. Slider can be dynamically changed by the user to any slide by clicking on the button. You can add many photos, buttons to change will be created automatically.
You can also add fields such as title or description to the [sliderList](https://github.com/TEHAQUE/ReactJS-Components/blob/c7c571d8856b02401260069b4a693458ec47930e/slider%20with%20timer/slider.jsx#L5) table and place them somewhere on the page, similarly to [photos in a slider](https://github.com/TEHAQUE/ReactJS-Components/blob/c7c571d8856b02401260069b4a693458ec47930e/slider%20with%20timer/slider.jsx#L53).

### For the component to work properly:

- import like any Component:

```javascript
import { Slider } from "@twohandstudio/quickblocksui";
```

- create one variable or state (for example):

```javascript
const sliderList = [
  {
    id: 0,
    img: "https://picsum.photos/1920/1080?random=1",
  },
  {
    id: 1,
    img: "https://picsum.photos/1920/1080?random=2",
  },
];
```

- pass it to Component:

```javascript
<Slider sliderList={sliderList} />
```

- also you can now change slide display time by adding (example for 20 sec):

```javascript
<Slider sliderList={sliderList} animDuration={20} />
```

### Additional instructions

- It is required to style the elements, because the base style I created may not work in some projects. it all depends on where you will be using it and what your project requires.
- If you change [slide display time](https://github.com/TEHAQUE/ReactJS-Components/blob/c7c571d8856b02401260069b4a693458ec47930e/slider%20with%20timer/slider.jsx#L37), don't forget to change the **_aniamtion-duration_** value in the [animate](https://github.com/TEHAQUE/ReactJS-Components/blob/c7c571d8856b02401260069b4a693458ec47930e/slider%20with%20timer/styl.css#L40) class to the time you want the slide to last.