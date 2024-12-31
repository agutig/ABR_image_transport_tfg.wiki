# Introduction

In this second part of the system, we will evaluate the ABR logic in its entirety, 
instead of focusing exclusively on the predictor. Our primary goal is to maximize the requested bitrate without exceeding the channel's capacity, thus optimizing image quality while maintaining a stable framerate. To achieve this, we will compare the channel's maximum capacity with the bitrate requested and confirmed by the server.

For this test, we will use the three-segment testing system defined in the following link: [Test](https://github.com/agutig/ABR_image_transport_tfg/wiki/Benchmarks)

It is important to note that exceeding the channel's capacity does not immediately result in a loss of communication but causes delays in image transmission and a reduction in framerate. However, if the difference between the requested bitrate and the channel's capacity becomes too large, there is a risk of completely losing communication.

In the following figure, it can be observed that, in general terms, the system operates appropriately, aiming to stay below the channel capacity threshold. Additionally, it adapts to the various artifacts presented in the different segments of the experiment, thus demonstrating its ability to adjust and optimize under varying network conditions.

<img src="https://github.com/agutig/media_repository/blob/main/pictures/benchmark_3.png" alt="Benchmark" width="600">
- <span style="color:purple;">**Purple**</span>: Applied configuration  
- <span style="color:black;">**Black**</span>: Channel capacity

## Segment A

In the stability segment (Segment A) of the simulation, we observe that it takes 38 seconds from the beginning to reach stability. Although the simulation starts at the lowest quality, the ascent is relatively slow, showing two irregularities: one during the initial moments and another during the jump from 10 to 12.5 megabits per second. This performance is due to the configuration of the ABR system, which has been designed to follow a safety-first philosophy. In this context, bitrate increments are limited to one step at a time, starting from the lowest setting, which prolongs the transitional period, especially when using a bitrate ladder with multiple steps.

On the other hand, the limitation of the maximum bitrate allows the bitrate ladder to be restricted to configurations below this threshold, significantly shortening the ascent time without sacrificing resolution quality by using larger steps. Additionally, two instances of network instability were observed, which slowed down the upward process. These moments of instability have a negative effect amplified by the anti-ripple filter, which prevents irregular patterns from consecutively ascending, thereby increasing the total time required to reach stability.

During the rest of Period A, one of the three possible behaviors is observed, which can be adjusted according to the configuration:

1. The maximum bitrate is configured.
2. The channel capacity is well above the maximum bitrate available for the highest step and the video content.
3. The channel is limited, and no configuration has been previously defined.

Of the three options, the one currently active is the last and most complex, where the system attempts to adjust to the ideal rate by analyzing the available data. This alternative highlights one of the main weaknesses of the system. As shown in Figure , there is a possibility that the system may request a configuration exceeding the channel's maximum threshold. This can negatively impact the framerate when implementing the change, only to revert to the previous configuration, causing a ripple effect between the optimal configuration and the subsequent one. This phenomenon occurs because, in this situation, the difference between the maximum rate and the predicted value is so small—even near the channel limit—that the decision threshold becomes extremely narrow.

When this ripple effect occurs, the anti-ripple filter is activated, which prevents this pattern from repeating ‘n’ consecutive times, according to the configured filter order. Currently, with a fourth-order filter active, the filter only reactivates every four time windows, thus smoothing the system's response.

In comparison to the other two scenarios, if the channel capacity significantly exceeded the maximum video quality, the system's response would fully stabilize during periods of stability. In this case, even without reaching the highest level of the bitrate ladder, the system would detect that the received rate would not change in subsequent configurations, maintaining that level until there is a change in network conditions or video content. On the other hand, in a scenario where the codec's maximum bitrate is limited, the bitrate ladder is shortened, preventing the system from ascending beyond the established limit and mitigating the ripple effect problem.

As a conclusion for this analysis, it can be observed that, in general terms, the system responds robustly and adequately. However, it presents two associated problems: the difficulty of reaching an optimal maximum under regular conditions, due to temporal estimation being exclusively client-side, and the proximity of the maximum rate to the channel limit, which narrows the decision threshold. These issues can be effectively resolved by introducing a maximum desired quality threshold and softening the ripple filter order, further optimizing the system's performance.

<img src="https://github.com/agutig/media_repository/blob/main/pictures/benchmark_4.png" alt="Benchmark" width="600">
- <span style="color:purple;">**Purple**</span>: Applied configuration  
- <span style="color:black;">**Black**</span>: Channel capacity

By repeating the experiment with a limit of 15 Mbit/s and reducing the filter order to two, the results shown in the previous Figure are obtained. In this new scenario, the time required to reach stability is significantly reduced, achieving a stable state in approximately fifteen seconds. Additionally, a reduction in the frequency of ripple occurrences is observed, consistently remaining below the maximum quality threshold.

As can be seen, introducing a maximum quality limit helps minimize two of the system's main weaknesses: stabilization time and ripple frequency. These adjustments not only improve the system's efficiency but also optimize its overall performance, enabling more precise control and faster adaptation to changing network conditions.
## Segments B and C

In Segment B, the adjustment made proves to be adequate, as no ripple exceeding the optimal quality threshold of 15 Mbit/s is detected. This adjustment allows the system to anticipate network behavior and largely stay below the channel capacity threshold. Furthermore, the system takes advantage of network fluctuations to opportunistically increase quality, efficiently optimizing image quality.

As for Segment C, the channel configuration demonstrates its ability to anticipate an abrupt drop to 8 Mbit/s. The algorithm not only responds appropriately to this sudden decrease but also adapts to the continuing downward trend, consistently staying below the threshold. However, it is important to note that at two specific moments, around seconds 110 and 125, this threshold is exceeded, causing a temporary slowdown in the framerate.

## Conclusions

In conclusion, the algorithm provides optimal adjustment under challenging conditions, maximizing image quality without introducing significant irregularities in the framerate. However, it is essential to remember that the effectiveness of this adjustment also depends on the initial configuration and the user's criteria. Therefore, more conservative or riskier approaches may be preferred depending on the needs and expectations of the environment. For the experiment, a balanced configuration was chosen to achieve a trade-off between image quality and framerate stability.



