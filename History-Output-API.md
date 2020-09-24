# Contents
- [Host Model API](#host_model_api)
- [CCPP API](ccpp_api)
- [API Internals](api_internals)

# Host Model API

# CCPP API

# API Internals
- `hist_new_field`: Create a new field
- `hist_new_buffer`: Create a new field buffer for processing captured diagnostic information
- `hist_buffer_accumulate`: Accumulate field data according the buffer's processing method (e.g., average, last value) and sampling rules.
- `hist_buffer_norm_value`: Return the field's normalized value