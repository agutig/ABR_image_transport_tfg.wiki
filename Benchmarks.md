# Benchmarks

Since this project pioneers the application of ABR systems for robotics, there is currently no standardized ABR benchmark specifically tailored to evaluate such systems. Evaluating multimedia ABR systems is inherently complex because their ultimate goal—Quality of Experience (QoE)—can vary significantly from the requirements of robotics applications. Despite this limitation, a custom benchmark test was designed to analyze the system's performance under different network conditions.

The benchmark test is based on injecting the **Big Buck Bunny** video encoded at FHD (1920x1080) resolution and 30 fps. The test simulates three distinct network conditions, referred to as **segments A, B, and C**, to represent various real-world scenarios:

- **Segment A**: Simulates a stable network environment with a constant channel capacity of 15 Mbps for 60 seconds. This condition represents optimal conditions for transmission, where throughput remains consistently higher than the video's maximum bitrate.

- **Segment B**: Introduces sinusoidal oscillations in the channel capacity, centered around 14 Mbps with a 1 Mbps amplitude, lasting for 38 seconds. This condition replicates periodic variations in the network, challenging the system to adapt dynamically to the fluctuating capacity.

- **Segment C**: Represents a network with degrading conditions, starting with an abrupt drop to 8 Mbps, followed by a gradual decrease in channel capacity over 50 seconds. This segment tests the system's ability to handle sudden drops and progressively worsening network quality.

Each segment is carefully designed to vary throughput over time, emulating the dynamic nature of real-world network environments. These scenarios provide critical insights into the system's adaptability and performance under different stress levels, ensuring it meets the unique requirements of robotics applications.


### Index
* [Predictor's Benchmark](https://github.com/agutig/ABR_image_transport_tfg/wiki/Predictor-Tests)
* [Full system's benchmark](https://github.com/agutig/ABR_image_transport_tfg/wiki/Complete-algorithm-benchmark)
* [Comparison with Theora](https://github.com/agutig/ABR_image_transport_tfg/wiki/Comparison-with-Theora-%28Humble%29) (Outperforms it by far)


### Network Configuration Script

The network behavior for each segment was simulated using the following **Bash script**. It dynamically adjusts the network conditions to reflect the desired throughput patterns and logs the bandwidth over time to a CSV file:

For the creation of the experiments, this script was used: 


```bash
#!/bin/bash
# General Configuration
INTERFACE="" # Network interface name
TOTAL_DURATION=130
BURST_SIZE="32kbit"
LATENCY=400

# Segment A Configuration
DURATION_A=60
CONSTANT_RATE=15

# Segment B Configuration
DURATION_B=38
BASE_RATE=14
AMPLITUDE=1
FREQUENCY=0.10

# Segment C Configuration
DURATION_C=50
START_RATE=9

# CSV file to store data
CSV_FILE="network_behavior_log.csv"

# Function to apply bandwidth limit and log to CSV
apply_tc() {
  local rate=$1
  local timestamp=$(date -u +%s.%N)
  # Apply bandwidth limit with 'tc'
  sudo tc qdisc replace dev "$INTERFACE" root tbf rate "${rate}mbit" burst "$BURST_SIZE" latency "${LATENCY}ms"
  # Log to CSV file
  echo "$timestamp,$rate" >> "$CSV_FILE"
  # Display in terminal
  echo "[$timestamp] - Bandwidth: ${rate} Mbits/s"
}

# Function to clean up 'tc' configuration at the end
cleanup() {
  sudo tc qdisc del dev "$INTERFACE" root
  echo "Cleanup completed."
}
trap cleanup EXIT

# Initialize CSV file and add header
echo "timestamp,rate_mbps" > "$CSV_FILE"

# Segment A - Constant connection
echo "Starting Segment A..."
for ((i = 0; i < DURATION_A; i++)); do
  apply_tc "$CONSTANT_RATE"
  sleep 1
done

# Segment B - Irregular behavior
echo "Starting Segment B..."
for ((i = 0; i < DURATION_B; i++)); do
  # Create a sinusoidal pattern for reproducible chaotic behavior
  # Formula: RATE = BASE_RATE + AMPLITUDE * sin(FREQUENCY * i * 2 * pi)
  RATE=$(echo "$BASE_RATE + $AMPLITUDE * s($FREQUENCY * $i * 2 * 3.14159)" | bc -l)
  RATE=$(printf "%.2f" "$RATE") # Format to 2 decimal places
  apply_tc "$RATE"
  sleep 1
done

# Segment C - Progressive bitrate reduction
echo "Starting Segment C: Gradual bitrate reduction to 0 over ${DURATION_C} seconds..."
for ((i = 0; i < DURATION_C; i++)); do
  # Calculate current rate based on progressive reduction
  # Formula: RATE = START_RATE * (1 - i / DURATION_C)
  RATE=$(echo "$START_RATE * (1 - $i / $DURATION_C)" | bc -l)
  RATE=$(printf "%.2f" "$RATE") # Format to 2 decimal places
  apply_tc "$RATE"
  sleep 1
done

cleanup
```

