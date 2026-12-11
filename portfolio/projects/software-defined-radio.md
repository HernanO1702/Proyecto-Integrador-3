# Software-defined radio with GNU Radio

[Portfolio](../README.md) · RF and signal processing

Our team used GNU Radio to explore two receiver designs and then established a wireless link with a second software-defined radio.

## Receiving AM and FM broadcasts

For both experiments, a commercial station supplied the transmitted signal. The SDR provided samples to GNU Radio. The information we needed to extract from those samples depended on the modulation.

| Signal | Where the information is carried | Laboratory result |
| --- | --- | --- |
| AM | Variations in carrier amplitude | We received and demodulated a commercial AM broadcast. |
| FM | Variations in instantaneous frequency | We received and demodulated a commercial FM broadcast. |

## From a receiver to an end-to-end link

With two SDR devices, we could work on both sides of the radio channel. One device transmitted a signal over the air and the other received it. We established the link using GNU Radio.

This was a functional demonstration. Measuring link margin or bit error rate would require a separate test with a defined transmit level, channel conditions and reference data.

## Team credit

These experiments were part of our collaborative lab work at Universidad ORT Uruguay. They extend the team’s modulation report, originally hosted in `manueloyh/informe-obligatorio-modulacion`. The results above refer to the additional experiments.
