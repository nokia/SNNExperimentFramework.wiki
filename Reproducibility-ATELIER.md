Reproduciblity guidelines on how to replicate the experiments and results obtained in the paper [ATELIER]() (The link will be updated once the paper will be publicly available)

## Datasets

The datasets generated and produced by the ATELIER experimetns are avilable on ZENODO at the following links:

- Dkr5G experiments, [part-1]() [part-2]() (The dataset is still under review by zenodo, the link will be updated once available)
- [ATELIER training results]() (The dataset is still under review by zenodo, the link will be updated once available)

### Dkr5G Dataset specifications

This dataset has been generated using the docker 5G tool to emulate the distribution of a real-time video using [srsRAN](https://www.srsran.com), refer to the [tools]() section for a detailed description on how this emulator operates.

#### Extract dataset

Download all the 16 `tar.gz` files in the same directory and extract with the following command:

```
cat *.tar.gz* > all.tar.gz
gzip -d all.tar.gz
tar -xf all.tar
```

Avoid verbose output.
Substitute `<output_dir>` with the directory where to extract all the files.

Once extracted in the directory you will find two main items:
- `statistics.csv` This file contains a wrap-up of all the statistics from all the experiments executed, all the experiment ids, the network KPIs and the QoE (VMAF) value.
- All the raw experiments log files.

#### Statistics.csv

This comma separated CSV file contains the following felds:

- **second**, this value identify the transmission second the statistics refers too;
- **packet_drop_rate**, packet drop rate (received_packets/transmitted_packets), this value can be negative when some delayed packets are received in the following seconds in respect to the originated one;
- **byte_drop_rate**, same as **packet_drop_rate** but for the bytes transmitted and received; 
- **avg_timeDelta**, this value measure the average reception difference time delta between all the packets in the second; 
- **std_timeDelta**, same as before but measures the standard deviation;
- **Skw_timeDelta**, same as before but measures the skewness; 
- **kur_timeDelta**, same as before but measures the kurtosis; 
- **vmaf**, measures the average VMAF value for the frames displayed during the second in consideration;
- **exp_id**, identify the experiment that has produced this KPIs;
- **video**, describes the video used during the experiment;
- **problem**, describes the problem applied during ht experiment, the value could be one of `[drop, delay, good]` where `good` identifies that no problem has been applied
- **value**, describes the magnitude of the problem applied, for drop it's the drop rate percentage applied, the ms of delay applied for the second case and for the good scenario it's always 0.

This file can be used to compare a describe the evolution of the VMAF/QoS KPIs with different problematic applied.

#### Raw logs

Each experiment folder follows the following structure.
The name of the folder identifies the video used, the problem applied and when the experiment has been recorded, for example:

```
bunny-drop-0.05-03.04-2023-13.11.09
```

it's the root folder for an experiment executed using the `bunny` video, applying a drop rate of 0.05 and it has been recorded the 03.04-2023.

Inside the folder the structure is the following:

- **clinet_result** this folder contains all the information collected on the client side
  - **log_ffmpeg.out** file used to store log messages displayed by ffmpeg on stout
  - **output_video.mp4** video received by the client and streamed to file using ffmpeg (the name might change between experiemnts)
  - **packets.csv** comma separated csv file saved using terminal wireshark containing `[frame, arrival_time, diff_time, frame_len, id, ...]` the latest information are usually left blank.
  - **stream.sdp** configuration file to connect to the stream used by the ffmpeg client
- **dockerfiles/docker-compose.yaml** this file contains the docker compose configuration used for this particular experiment. be awere that absolute paths has been used, so to reproduce a particular configuration it's required to modify accordingly such paths. 
- **enb_home** directory left empty
- **enb_tmp** this folder contains all the statistics obtained at the node interface, and different levels of abstraction from the original packets stream
  - **data.csv**, csv file containing the network KPIs statistics separated for each second of streaming;
  - **enb_metrics.csv**, statistics obtained directly from srsRAN during the operating period, like `dl_brate`, `ul_brate` cpu usage etc, this statistics has not been used in our study
  - **enb_packets_cleaned.csv**, cleaned version of the packets csv file that contains only the following fields `[frame, arrival_time, diff_time, frame_len]`, some elements are in scientific notations, i.e. 2.8e-05;
  - **enb_tcpdump.pcap** pacp file containing all the packets recorded using tcpdump
  - **net_stats.csv**, intermediate version of `data.csv`
- **logs/log.csv**, file used to log Dkr5G specific logs, the file it's empty.
- **server_results**, this folder contains all the information collected at the core level, there are files that contains the stdout and stderr of different commands lie tc and the vmaf computation
  - **epc_captured.pcap**, packet folow captured at the core interface using tcpdump
  - **epc_packets.csv**, like `enb_tmp/enb_packets_cleaned.csv`
  - **local.mp4**, original video streamed from the core net
  - **log_ffmpeg.out**, ffmpeg logs during the streaming
  - **tc_down.err/out**, error and standard out from the tc down command
  - **tc_set.err/out**, error and standard out from the tc set command used to configure the interface
  - **trimmed.mp4**, trimmed version of `local.mp4` used to allign with the first key-frame received the user
  - **trimming.out**, output from the trimming script
  - **vmaf.csv**, vmaf raw statistics for all the frames, contains multiple QoE statistics, like motion, adm, vif and vmaf
  - **vmaf.out**, output of the VMAF computation using FFMpeg
- **statistics.csv**, intermediate output during the merge of the QoE and QoS statistics
- **stat_updated.csv**, final CSV that describes the evolution of this experiemnt with all the information associated to it.

### ATELIER training results

The data produced by the ATELIER traning are collected in multiple `tar.gz` files on zenodo.
Please download all the parts before extracting the archive with the following command:

```
cat *.tar.gz* > all.tar.gz
gzip -d all.tar.gz
tar -xf all.tar
```

Avoid verbose output.

The folder structure is organized as follows:
- **comparison-<video>-19-12-2023**, this folder contains the aggregated information from all the techniques `[trivial, SL, SL-RL]` and all the VMAF thresholds applied `[80, 90, 99]` and the plots generated using the aggregated information;
- **comparison-<video>-<VMAF>-19-12-2023**, this folder separates the information for each VMAF level;
- **sankey_plot**, this folder cotains the sankey plots generated;
- **SL**, folder containing the results from the "self labeling" experiments;
- **SL-RL**, folder containing the results from the "self labeling + reinforcement learning" experiments;
- **Trivial**, folder containing the results from the "trivial" experiments;
- **UMAP-plots**, UMAP generated plots