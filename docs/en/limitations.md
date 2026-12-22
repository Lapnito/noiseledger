# NoiseLedger: Spectrum Analyzer - limitations

Maintained by the developer (lapnito.cz s.r.o.). Verified against the stores on 2026-11-27.

NoiseLedger is a phone app that estimates sound level with the built-in microphone. It is not a certified measuring instrument.

## How accurate is NoiseLedger?

NoiseLedger readings are approximate and vary between devices, because the app uses the phone's built-in microphone. The Google Play listing says to use the calibration wizard to improve them. The accuracy note in that listing reads: "This is a useful indicator, not a certified instrument."

## Can I use NoiseLedger for legal or workplace-compliance measurements?

No. For legal, workplace-compliance or safety-critical measurements, use a calibrated Class 1 or Class 2 sound level meter. This disclaimer is in the Google Play listing and applies to the noise dosimeter as well. The developer's README adds that an export is sometimes accepted as informal evidence, but formal legal or regulatory work needs a calibrated Class 1 or Class 2 meter.

## When are NoiseLedger readings unreliable?

NoiseLedger is least reliable at the quiet and loud ends of the range. The developer's README, written for iPhone, gives these limits:

- Below about 30 dB, the noise floor of the microphone dominates. A silent room can read around 35 dB.
- Above about 110 dB, the microphone clips. The app's clipping detection warns you when this happens.
- Between 40 and 95 dB, the README states readings within 2 to 3 dB after calibration.

The store listings give no accuracy figures. Treat the README numbers as the developer's guidance, not as a certified specification.

## Does NoiseLedger record audio?

No. NoiseLedger analyses audio live and never records, stores or uploads it. You cannot play back the sound of an event. A report shows levels and times, not what the noise was.

## Does NoiseLedger sync between devices?

No. NoiseLedger has no account and no cloud, so measurements stay on one device. You move data by exporting PDF, CSV or PNG.

## Which details do the stores not state?

- Minimum Android version: not stated in the store listing
- Download size: not stated in the store listing

## When is another tool the better choice?

Choose a calibrated Class 1 or Class 2 sound level meter when a measurement must stand up in a legal, regulatory or safety setting.
