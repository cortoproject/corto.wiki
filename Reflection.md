## Overview
Objects in Corto are described by metadata. They have a state, attributes, type, and depending on which attributes are enabled, more parameters that can be inspected. This section describes the functions that will allow you to retrieve the metadata of an object.

### Available for all objects
##### cx_type cx_typeof(cx_object object)
##### cx_int32 cx_countof(cx_object object)
##### cx_int8 cx_stateof(cx_object object)
##### cx_bool cx_checkState(cx_object object, cx_int8 state)
##### cx_bool cx_checkAttr(cx_object object, cx_int8 attr)
##### cx_bool cx_instanceof(cx_type type, cx_object object)

### Available for SCOPED objects
##### cx_string cx_nameof(cx_object object)
##### cx_object cx_parentof(cx_object object)
##### cx_string cx_fullname(cx_object object, cx_id buffer)

### Available for PERSISTENT objects
##### cx_time cx_timestampof(cx_object o);
##### cx_object cx_ownerof(cx_object o);