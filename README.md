# Sign-to-Text Model

An image classification model trained with [Google Teachable Machine](https://teachablemachine.withgoogle.com/) to recognize sign images and turn them into text labels. It runs in the browser with TensorFlow.js.

![TensorFlow.js](https://img.shields.io/badge/TensorFlow.js-1.7-orange) ![Teachable Machine](https://img.shields.io/badge/Teachable%20Machine-image-blue)

## What's inside

| File | Purpose |
| :--- | :--- |
| `model.json` | Model architecture (MobileNet-based, 224 x 224 RGB input) |
| `weights.bin` | Trained weights |
| `metadata.json` | Class labels and image size |

The model has 30 classes, labelled `0071` to `0100`. Each label is a sign ID; map the IDs to the words or letters they stand for in your app.

## Use it in a web page

```html
<script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@1.7.4/dist/tf.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@teachablemachine/image@0.8/dist/teachablemachine-image.min.js"></script>
<script>
  const URL = "./"; // folder that holds model.json, metadata.json and weights.bin

  async function run() {
    const model = await tmImage.load(URL + "model.json", URL + "metadata.json");
    const img = document.getElementById("sign");      // an <img> of a sign
    const predictions = await model.predict(img);
    predictions.sort((a, b) => b.probability - a.probability);
    console.log(predictions[0].className, predictions[0].probability);
  }
  run();
</script>
```

Serve the folder with a local server (for example `python3 -m http.server`), because browsers block loading model files from `file://`.

## Retrain or extend

Open Teachable Machine, choose **Image Project**, add your own classes, train, and export as **TensorFlow.js**. Replace the three files here with the new export.

## Developer

Developed by **Yahya Alariny**. Questions or collaboration: [yahya.alariny.org](https://yahya.alariny.org/).
