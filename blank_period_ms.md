## [[Parameters struct (P)]]

Threshold to disable spike detection when global CAR (CAR: common average reference) exceed certain threshold ([[blank_thresh]], [[MAD]] unit). The recordings are binned by [[P]].[[blank_period_ms]] length and SD of each bin is calculated. Spike detection is disabled by multiples of [[P]].[[blank_period_ms]].

# See also
[[P]], [[blank_period_ms]]