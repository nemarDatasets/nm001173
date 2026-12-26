# Causality Analysis — Simulated Time Series Dataset

Five simulated five-node time series provide a benchmark for estimating directed connectivity. All five cases from the upstream BIDS archive are included. No humans or animals took part.

## Files and labels

Each folder from `sub-01` through `sub-05` represents one simulated case. The upstream label `task-random` refers to the Random Model simulation. Each case has one BrainVision data file, header and marker file. The marker files contain no events.

Each node has 10,000 samples at 256 Hz. That gives 39.0625 seconds per case and 195.3125 seconds across the five cases. The duration counts all samples, including the last sample interval.

The channel labels `x1` through `x5` identify model nodes. The files retain the upstream EEG channel type and microvolt units. BrainVision describes the file format. The simulation used no acquisition hardware, scalp electrodes or physical reference.

## Known connections

The upstream README identifies two independent noise sources, x1 and x4. It gives delays of 3 for x1 → x2, 2 for x1 → x3 and 5 for x4 → x5. It leaves the delay unit unspecified.

## Source

Hanwei Liu, *Causality Analysis — Simulated Time Series Dataset*, [Zenodo record 19210725](https://doi.org/10.5281/zenodo.19210725). The record links this archive to release v1.1.0.

The source archive `bids.zip` contains a BIDS export made with MNE-BIDS 0.18.0. All five signal files match the archive byte for byte. The headers and marker files differ only in line endings. This copy omits the archive wrapper, the acquisition manufacturer field and five demographic columns filled entirely with `n/a`. It describes each node in the channel tables and each simulated case in the participant metadata.

The added [NeuralReport summary](derivatives/neuralreport/README.md) uses EEG terminology for the simulated cases. The loader checked all five cases. The light report uses the first three cases for its plots.

## Licence

The Zenodo record specifies [CC-BY-4.0](LICENSE). The archive metadata lists CC0. This copy follows the Zenodo record and credits Hanwei Liu.

## Ethics

This dataset consists of simulated time series data (Causality Analysis — Simulated Time Series Dataset) and contains no human or animal subject recordings. No institutional ethics approval or IRB protocol number applies.
