<script setup>
import { useTemplateRef, onMounted, ref } from 'vue'
import '@divkitframework/visual-editor/dist/divkit-editor.css';
import { DivProEditor } from '@divkitframework/visual-editor';

const editor = ref(null)

var instance

onMounted(() => {

    instance = DivProEditor.init({
        renderTo: editor.value,
        value: JSON.stringify({
            "card": {
                "log_id": "test",
                "states": [{
                    "state_id": 0,
                    "div": {
                        "type": "container",
                        "orientation": "overlap",
                        "items": [{
                            "type": "text",
                            "text": "Hello world"
                        }]
                    }
                }]
            }
        })
    });
    
});

function onSaveClick() {
    console.log(instance.getValue());
}

</script>

<template>
<button @click="onSaveClick">Save</button>
<div ref="editor" class="div-editor"></div>
</template>

<style>
.div-editor {
  width: 100%;
  height: 100vh;
}
</style>
