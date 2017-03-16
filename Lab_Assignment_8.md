## Name : Barath Naravula Loganathan

### UMKC Student ID : 16628941

### Class Student ID : 28

***

**Question**

# **1) TensorFlow programming**

Write a TensorFlow program for the following Task. a. Implement SoftMax Classification for Image Dataset that is not covered in class. Report accuracy,  b.Visualizations(Tensor Board): training and testing both.

## _**Solution**_

**DataSet:** Image of binary **0** and **1** image in black background.

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_8/Documentation/11.png)

Training the train dataset : SUCCESS

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_8/Documentation/1.png)

Testing the dataset : SUCCESS

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_8/Documentation/2.png)

Tensor Board - Historgram

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_8/Documentation/3a.png)

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_8/Documentation/3b.png)

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_8/Documentation/3c.png)

# **2)  Google Cardboard App**

Develop a Cardboard App that is relevant to your own project360 Video Viewer with an additional feature such as  

a.Spatial audio

b.Head tracking

c.User input event handling

d.Game

## _**Solution**_

**Data Set** - BDAA Project - Climate Change VR
 
**Data Type** - 360 video of Climate Change

Following three screen shot is 360 view of Climate change dataset related to our project.
Note : Part 1,2,3 screen shot is single view of 360 split into three images
 
Part 1:
![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_8/Documentation/5.png)

Part 2:
![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_8/Documentation/4.png)

Part 3:
![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_8/Documentation/6.png)

Other Screen shots:

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_8/Documentation/7.png)

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_8/Documentation/8.png)

For implementation of Additional feature (Spatial Audio,Head Tracking,User input event handling,game), developed and extended the treasure hunt game as below where you need to find the cube in space

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_8/Documentation/10.png)

![](https://github.com/barathnl/CS5542_BDAA_LabAssignment/blob/master/Lab_Practical_8/Documentation/12.png)

**Spatial Audio:**

`
@Override
  public void onPause() {
    gvrAudioEngine.pause();
    super.onPause();
  }
  @Override
  public void onResume() {
    super.onResume();
    gvrAudioEngine.resume();
  }
  @Override
  public void onRendererShutdown() {
    Log.i(TAG, "onRendererShutdown");
  }
  @Override
  public void onSurfaceChanged(int width, int height) {
    Log.i(TAG, "onSurfaceChanged");
}
`

`public void run() {                
                gvrAudioEngine.preloadSoundFile(OBJECT_SOUND_FILE);
                sourceId = gvrAudioEngine.createSoundObject(OBJECT_SOUND_FILE);
                gvrAudioEngine.setSoundObjectPosition(
                    sourceId, modelPosition[0], modelPosition[1], modelPosition[2]);
                gvrAudioEngine.playSound(sourceId, true /* looped playback */);               
                gvrAudioEngine.preloadSoundFile(SUCCESS_SOUND_FILE);
              }
            })
.start();`

**Head Tracking:**

`public void onNewFrame(HeadTransform headTransform) {
    setCubeRotation();
    Matrix.setLookAtM(camera, 0, 0.0f, 0.0f, CAMERA_Z, 0.0f, 0.0f, 0.0f, 0.0f, 1.0f, 0.0f);
    headTransform.getHeadView(headView, 0);
    headTransform.getQuaternion(headRotation, 0);
    gvrAudioEngine.setHeadRotation(
        headRotation[0], headRotation[1], headRotation[2], headRotation[3]);    
    gvrAudioEngine.update();
    checkGLError("onReadyToDraw");
}`

**User Input Handling:**

`private boolean isLookingAtObject() {
    Matrix.multiplyMM(modelView, 0, headView, 0, modelCube, 0);
    Matrix.multiplyMV(tempPosition, 0, modelView, 0, POS_MATRIX_MULTIPLY_VEC, 0);
    float pitch = (float) Math.atan2(tempPosition[1], -tempPosition[2]);
    float yaw = (float) Math.atan2(tempPosition[0], -tempPosition[2]);
    return Math.abs(pitch) < PITCH_LIMIT && Math.abs(yaw) < YAW_LIMIT;
}`
