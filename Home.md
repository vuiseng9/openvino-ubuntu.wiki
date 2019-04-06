# Checklist to supported samples/demos

## [Model Optimizer (Tensorflow)](https://docs.openvinotoolkit.org/latest/_docs_MO_DG_prepare_model_convert_model_Convert_Model_From_TensorFlow.html)
- [ ] Converting YOLO from DarkNet to Tensorflow and then to IR
- [ ] Converting FaceNet from TensorFlow
- [ ] Converting DeepSpeech from TensorFlow
- [ ] Converting Language Model on One Billion Word Benchmark from TensorFlow
- [ ] Converting Neural Collaborative Filtering Model from TensorFlow*
- [x] Converting TensorFlow* Object Detection API Models 
      
      ```scripts/run_mo_tf-obj-det.sh```
- [ ] Converting TensorFlow*-Slim Image Classification Model Library Models
- [ ] Converting CRNN Model from TensorFlow*

## [Samples](https://docs.openvinotoolkit.org/latest/_docs_IE_DG_Samples_Overview.html)
- [ ] Automatic Speech Recognition С++ Sample
- [x] Hello Autoresize Classification С++ Sample
- [x] Hello Infer Request Classification С++ Sample 
- [x] Hello Shape Infer SSD С++ Sample
- [x] Image Classification С++ Sample Async
- [x] Image Classification С++ Sample
- [ ] (Drop) LeNet Network Graph Builder С++ Sample
- [ ] Neural Style Transfer С++ Sample
- [x] Object Detection for SSD С++ Sample
- [ ] Perfcheck Sample - Performance estimation using asynchronous mode.
- [x] Benchmark Application
- [ ] Validation Application - validation scoring

## [Demos](https://docs.openvinotoolkit.org/latest/_docs_IE_DG_Samples_Overview.html)