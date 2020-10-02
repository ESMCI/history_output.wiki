# Contents
- [Host Model API](#host_model_api)
- [CCPP API](ccpp_api)
- [API Internals](api_internals)

# Host Model API

# CCPP API

# API Internals (hist_api)
- `hist_new_field` (hist_api): Create a new field
- `hist_new_buffer` (hist_api): Create a new field buffer for processing captured diagnostic information
- `hist_buffer_accumulate` (hist_api Accumulate field data according the buffer's processing method (e.g., average, last value) and sampling rules.
- `hist_buffer_norm_value` (hist_api): Return the field's normalized value
- `hist_buffer_clear` (hist_api): Clear the buffer's accumulation state
- `hist_buffer_accum_type` (hist_api): Return a string describing the accumulation method used by this buffer