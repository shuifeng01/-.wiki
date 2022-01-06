#  关于opengles与摄像头预览与编码
## 数据的流动---- 摄像头数据（yuv格式）---openGL（处理）---surfaceview或textureview预览  mediacodec编码

1、egl环境的创建

2、获取egl创建的纹理id，绑定到摄像头的surface上

3、### surface方式：传入mediacodec的surface使用makeCurrent()方法绑定上下文环境，使用swapBuffers()方法交换数据，更新数据到mediacodec编码

4、 ### 裸数据方式：使用GLES30.glReadPixels(0, 0, width, height, GLES30.GL_RGBA, GLES30.GL_UNSIGNED_BYTE, rgbaBuf);方法获取rgba数据，
                  将rgba数据转换为yuv数据，然后传入mediacodec进行编码


