# Learning 0.5.1 descriptor release

The Learning schema definitions match 0.5.0. This release embeds the Core 0.5.3 descriptor closure, including the ProtoArc field-path descriptor. Existing Learning 0.5.0 grants remain available at their original digest.

Regenerate from the Learning owner sources and the `qune_core_0_5.fds` emitted by the pinned Core build.

```sh
"$PROTOC" -I"$LEARNING_PROTO" --descriptor_set_in="$CORE_FDS" \
  --include_imports --descriptor_set_out=/tmp/learning.fds \
  quneic/learning/v1/learning.proto quneic/learning/v1/courseware.proto
cmp /tmp/learning.fds learning.fds
```
