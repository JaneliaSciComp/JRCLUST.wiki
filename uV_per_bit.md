## [[Parameters struct (P)]]

This parameter indicates microvolts per bit. It's automatically calculated by `makeprm` command using the following info.  
* ADC voltage range (-`V`..`V`) in volt
* Number of bits (`nbits`)
* Amplifier gain (`gain`)
* `uV_per_bit` = 2 * `V` / 2^`nbits` / `gain` * 1e6