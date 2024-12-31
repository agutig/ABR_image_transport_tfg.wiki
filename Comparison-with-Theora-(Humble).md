# Comparison with Theora (Humble) 

Theora is the current (non-adaptive) video codec used by image transport in ROS 2 (Humble 2024)[[1]](https://index.ros.org/p/image_transport/). This section aims to provide a direct comparison between Theora and the proposed ABR H264 codec.

For this purpose, the same three-segment test used throughout the project will be applied. For more details, you can refer to the following link: [link](https://github.com/agutig/ABR_image_transport_tfg/wiki/Benchmarks)

It is important to note that the evaluation of Theora cannot be conducted under completely identical conditions, as the measurements obtained from the ABR system correspond to the encoded messages received by the receiver. This implies that the same cannot be done with the Theora codec without modifying the code. 

For this reason, a visual approach has been chosen, comparing video frames corresponding to the same temporal instant, allowing for an observation of how both videos perform under the same conditions. While this section provides a textual description of the comparison, it is also possible to view the synchronized video directly:


[![Watch the video](https://img.youtube.com/vi/8eLEeWR9lw8/0.jpg)](https://www.youtube.com/watch?v=8eLEeWR9lw8)

For the video, **'Big Buck Bunny'** was used, an animation created by the Blender Foundation and made publicly available. It is widely used for video testing purposes. Specifically, its Full HD (1920 x 1080) version at 30 frames per second was utilized ([video [2]](http://distribution.bbb3d.renderfarming.net/video/mp4/bbb_sunflower_1080p_30fps_normal.mp4)).

## Video Description

### Segment A
![](https://github.com/agutig/media_repository/blob/main/pictures/benchmark_5.png)
---

_Comparison of the proposed system (left) versus Theora (right) in Segment A._


The first frame comparison is shown in the figure above. A few moments after the video begins, still within Segment A, it can be observed that the ABR video (image on the left) demonstrates a significant temporal advancement compared to its Theora counterpart (image on the right). This is due to the higher framerate fluidity in the ABR solution compared to Theora. However, the image quality is noticeably superior in the Theora codec, as it transmits at a constant and high bitrate from the beginning, whereas the ABR H.264 codec is still operating at its lowest quality levels.


### Segment B

![](https://github.com/agutig/media_repository/blob/main/pictures/benchmark_6.png)
---

_Comparison of the proposed system (left) versus Theora (right) in Segment B._

The figure shows the behavior during Segment B of the experiment, where the connection is irregular. Here, the image quality of both frames is similar, as the ABR system has reached its stability point and only reduces quality when network conditions require it. Notably, thanks to the H.264 codec's encoding efficiency, it is possible to achieve image quality comparable to Theora while using a lower data rate.

Additionally, it can be observed that the ABR system shows a significantly greater advancement in the video due to its ability to maintain a stable framerate, whereas Theora struggles to preserve a sense of smoothness in the image—a difference that becomes more pronounced over time.


### Segment C

![](https://github.com/agutig/media_repository/blob/main/pictures/benchmark_7.png)
---

_Comparison of the proposed system (left) versus Theora (right) in Segment C._


Finally, as shown in the figure, at the end of Segment C of the experiment, it can be observed that although Theora maintains good image quality, it fails to sustain transmission for more than a few additional seconds. This results in a complete loss of communication during the progressive quality degradation process, causing the image to freeze. In contrast, the H.264 codec successfully maintains video fluidity until the end of Segment C, progressively adjusting image quality as required by network conditions.

It is worth noting that the results of this comparison highlight not only the improvements introduced by the ABR system but also the benefits provided by the encoding efficiency of H.264. This underscores the complete proposal as an enhancement over the current technology provided by the 'Image transport' package. However, the performance of the ABR system in extending the transmission duration by adapting to the channel capacity represents an especially valuable feature for robots in critical missions, where maintaining stable and prolonged communication is crucial.


## References.
[1][Mihelich and Carroll, 2009] Mihelich, P. and Carroll, M. (2009). Ros2 image transport
package. https://index.ros.org/p/image_transport/. The package provides
efficient image transport in ROS2, supporting plugins for JPEG, PNG, and Theora
formats. License: BSD.

[2][Blender Foundation, 2008] Blender Foundation (2008). Big buck bunny, 30 fps. Video.
Disponible en https://peach.blender.org/.

