# Understanding ratecontrol

Ratecontrol is how a video encoder decides on the amount of bits to allocate for a specific frame. Most encoders have more than one ratecontrol system available. Selecting the best system and then properly configuring it is key to high-quality video transcoding.

The ratecontrol systems used by the `other-transcode.rb` tool target a specific bitrate rather than a fixed quality level. This is because using a fixed quality level can result in output larger than its input or, worse, output too low in quality to be mistaken for that input.

It seems counterintuitive, but targeting a specific bitrate makes it much more likely that in those low-motion scenes where the eye can linger, that enough bits are allocated to prevent [color banding](https://en.wikipedia.org/wiki/Colour_banding). And color banding is actually much more noticeable than artifacts like blockiness in high-motion scenes.

Rather than limiting the maximum bitrate to the same value as the target, the `other-transcode.rb` tool selects an average bitrate (ABR) ratecontrol system. This means that the encoder is allowed to adjust bitrate allocation to accomodate complexity and mitigate the risk of blockiness or other artifacts.
