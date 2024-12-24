## Predictor Tests

This section evaluates the performance of four predictors under varying network conditions: **instantaneous bitrate**, **arithmetic mean**, **harmonic mean**, and **median**. The goal is to analyze how each predictor estimates the bitrate and adapts to changing network capacities. All measurements are compared against the ideal transmission speed. The figures illustrate the relationship between channel capacity, represented by a dashed line (simulated by script), and the maximum ideal throughput, depicted in red. This ideal throughput is calculated as the size of the received message divided by the minimum latency between two messages, which ideally corresponds to the inverse of the framerate.The difference between the codec's transmitted bitrate and the channel's capacity is a critical factor for regulating the bitrate. This ensures a stable framerate by leveraging this gap effectively.

In the graphs, the predictors aim to estimate the channel capacity. Among them:
- **Instantaneous bitrate** and **arithmetic mean** perform poorly, leading to irregular behavior, particularly during network instabilities. These predictors introduce high-amplitude spikes that affect stability.
- In contrast, the **harmonic mean** and **median** show exceptionally accurate adjustments to the channel's response. 

<img src="https://github.com/agutig/media_repository/blob/main/pictures/photo_abr_benchmark_0.png" alt="benchmarks_pred" width="600">

To provide a clearer comparison, the visualization in the previous figure was refined, resulting in the next representation. This revised figure highlights that both the harmonic mean and the median adapt well to the morphology of the time series. However, the median predictor smooths the spikes, while the harmonic mean completely eliminates them, translating into superior performance overall.


<img src="https://github.com/agutig/media_repository/blob/main/pictures/photo_abr_benchmark_1.png" alt="benchmarks_pred" width="600">

Although the harmonic mean performs well in general, it inherently prioritizes smaller values and penalizes higher amplitudes. This makes it highly effective in the current context but also poses a risk in scenarios where small data packets are received. Since latency is measured exclusively at the receiver, a small packet size can result in a very low transmission speed, severely impacting system performance. This limitation aligns with warnings presented in [1] and [2].

To mitigate this issue, techniques such as **padding** could be applied, where packets are filled to a minimum bit size when transmitting messages with lower content. However, this would lead to resource wastage, which could be unacceptable in critical scenarios. On the other hand, the **median predictor** is more robust to irregular message sizes, as it downweights outliers on both ends—above and below the average—making it a highly compelling alternative.

In this project, the harmonic mean was selected as the default predictor due to its strong overall performance. Nevertheless, it is important to note that the median predictor may serve as an excellent alternative under certain circumstances.


____________________________________________________________________________________________
### References:

[1] Juluri, P., Tamarapalli, V., and Medhi, D. (2015). Sara: Segment
aware rate adaptation algorithm for dynamic adaptive streaming over http. In 2015
IEEE International Conference on Communication Workshop (ICCW), pages 1765–
1770.

[2] Xie, X., Zhang, X., Kumar, S., and Li, L. (2016). pistream: Physical
layer informed adaptive video streaming over lte. GetMobile: Mobile Computing and
Communications, 20:31–34.


