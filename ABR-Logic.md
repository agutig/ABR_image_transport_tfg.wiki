# ABR Logic
The ABR algorithm has been implemented based on throughput. This decision was made because incorporating a buffer for video segments would result in additional latency, and its small size could compromise the proper analysis of the transmission. However, these algorithms are closely dependent on two factors: the latency measurement method and the quality management logic.

![Global logic used](https://github.com/agutig/media_repository/blob/main/pictures/abr_logic_eng.png)

### Latency Measurement
The chosen method for latency measurement is **reactive latency**, which involves measuring latency exclusively with the time measurements obtained on the client side, independently of the timestamps sent by the server. This simplifies the implementation as it avoids the need to coordinate both involved machines. However, this approach has the limitation that latency measurement is based on the reception time of the previous packet, which causes the estimated bitrate to always be lower than the maximum possible due to the relationship between message size and the packet transmission cadence, corresponding in this case to the framerate.

In this context, the obtained estimate does not represent a global evaluation, as would be the case with a synchronization-based method. Instead, it provides a relative ratio concerning the minimum latency and maximum bitrate. These factors must be considered when implementing the quality management logic, which is detailed in the following sections.

### Startup Strategy
A **progressive bitrate** strategy has been adopted, starting with the lowest image quality and gradually scaling up to reach the optimal quality. This methodology ensures a smooth and adaptive introduction to the transmission environment, allowing adjustments based on real conditions of the medium while optimizing the end-user experience.

### Change Strategy
For adjustments in the bitrate ladder, a conservative strategy has been adopted, allowing an increment of `k=1` in each step. This approach seeks to minimize the possibility of the algorithm entering a chaotic state, maintaining system stability through gradual bitrate adjustments.

### Throughput Estimation
Throughput estimation is performed using a buffer designed to store instantaneous throughput measurements over a time window and determine a final scalar value using a predictor, as discussed in the theoretical framework chapter (Chapter 3). Finally, the **harmonic mean** has been chosen as the predictor, and its justification is presented in the experiments chapter (Chapter 5), where a comparative analysis of multiple predictors is conducted to evaluate their advantages and disadvantages.

The choice of window size can be adjusted through a JSON file (`config.json`) provided in the package, which allows regulating this and other parameters. In our specific case, a temporal window size of 0.5 seconds has been set. Increasing the window size provides greater smoothing and a larger sample set but can also slow down the system's adaptability and capture non-representative data due to the non-stationary nature of the environment.

The number of samples stored in the buffer will vary for each camera as it depends on the frame rate being received.

### Instability System and Instability Buffer
Once the received throughput estimator is implemented, this value is stored, and a voting system is initiated, comparing the prediction of the newly obtained window with the previous window. If both exceed a fraction of the maximum frame rate, communication will be considered highly unstable.

When instability is detected, an entry is added to the instability buffer. If this buffer fills up, a quality configuration `k` positions lower is immediately requested. This is useful when a network artifact creates a temporary bottleneck, causing the absence of packets followed by their arrival in a short period. This method allows identifying the nature of the connection, avoiding erroneous analysis, and reacting quickly by reducing quality to stabilize the network.

### Voting System
If the connection is stable, the values of the previous temporal windows are compared against a threshold determined as a fraction of the theoretical maximum bitrate. After applying a threshold to the measurements obtained in both windows, two values (true or false) are derived, and the algorithm makes the following decisions:

- **Both values exceed the threshold:** A request is made to increase `k` positions in the bitrate ladder, increasing image quality.
- **Both values are below the threshold:** A request is made to decrease `k` positions in the bitrate ladder, reducing image quality.
- **Values do not match:** The system is assumed to have reached some stability, and no action is taken.

### Maximum Transmission Rate (Optional)
Optionally, users can set a maximum image quality limit by restricting the maximum bitrate the codec can transmit. This prevents the possibility of reaching bitrate steps above the fixed value, ensuring transmission within established parameters.

### Inefficient Quality Detection
If, after ascending to a higher step by requesting a higher bitrate, no significant increase in the measured throughput is observed, this is considered a clear indication that the maximum available quality for the video content has been reached. Consequently, the ascent at that step will stop until an adjustment is required. This avoids unnecessary ascents to higher steps, which could result in sudden drops, thereby improving the overall system performance.

### Emergency System
An emergency mode has been incorporated for situations where the latency of received packets reaches a high threshold, also configurable in the JSON file, with a default value of 5. If latency exceeds this threshold, the communication is considered too slow, allowing the system to request the lowest image quality in the ladder, bypassing the `k` descent limitation.

### Anti-Ripple Filter
An anti-Ripple filter has been introduced to smooth repetitive oscillation patterns that may occur if the optimal quality lies at an intermediate point between two quality steps. This reduces the Ripple effect without affecting the performance at the lower step, generating a sufficient decision threshold for the system to stabilize adequately.

The filter uses the bitrate information updated in the previous step `(n − 1)`, the current bitrate `(n)`, and the estimated bitrate for the next step `(n + 1)`. Its activation logic is based on the following condition: if `bitrate[n − 1]` and `bitrate[n + 1]` are equal and greater than `bitrate[n]`, the filter activates, denying the quality ascent. This prevents undesired oscillations and promotes stabilization at an adequate quality level.

It is important to note that this filter cannot remain active continuously, as it could interfere with the overall system flow. In situations where network quality decreases, the filter could prevent a timely quality ascent in transmission. To address this, it is necessary to define a maximum number of consecutive filter activations so that its action is temporary, reducing the ripple frequency as this number increases.

Analogous to real filters, this parameter is called **filter order**. A higher order allows for more aggressive filtering, but this can also introduce artifacts. Therefore, finding the right balance is essential: a very high order may overly smooth the system, while a very low order might not be sufficient to control ripple.

______________________________________________________________________________________________________________________________________
### To cite it:

Gutiérrez García, Á. (2024). Desarrollo de un Sistema ABR para Transmisión de Vídeo en Tiempo Real en Entornos Robóticos [Trabajo de Fin de Grado, Universidad Rey Juan Carlos]. 
