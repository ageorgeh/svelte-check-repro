<script lang="ts">
  import { message, RefComponent } from "t";
  import type { Message } from "t";

  const value: Message = { text: message };

  Text.hi
</script>

<h1>{value.text}</h1>
<RefComponent text={value.text} />
