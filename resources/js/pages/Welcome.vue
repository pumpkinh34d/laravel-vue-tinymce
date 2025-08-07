<script setup>
import { Head } from '@inertiajs/vue3';
import { nextTick, onBeforeUnmount, onMounted, ref } from 'vue';

// Simula datos traídos de una base de datos
const editableContent = ref('<p>Este contenido viene de la base de datos y es editable.</p>');
const readonlyContent = ref('<p>Este contenido viene de la base de datos y es solo lectura.</p>');

function initEditors() {
    if (window.tinymce) {
        window.tinymce.remove('textarea.tinymce-editable');
        window.tinymce.remove('textarea.tinymce-readonly');

        // Editor editable
        window.tinymce.init({
            license_key: 'gpl',
            language: 'es',
            selector: 'textarea.tinymce-editable',
            plugins: 'code table lists',
            toolbar: 'undo redo | blocks | bold italic | alignleft aligncenter alignright | indent outdent | bullist numlist | code | table',
            menubar: true,
            readonly: false,
            height: 300,
            width: '100%',
        });

        // Editor solo lectura
        window.tinymce.init({
            license_key: 'gpl',
            selector: 'textarea.tinymce-readonly',
            toolbar: false,
            menubar: false,
            readonly: true,
            statusbar: false,
            height: 300,
            width: '100%',
            editable_root: false,
        });
    }
}

onMounted(async () => {
    // Simula un fetch de datos (puedes reemplazar esto por una petición real)
    // await fetchData();
    await nextTick(); // Espera a que el DOM se actualice con los nuevos datos
    initEditors();
});

onBeforeUnmount(() => {
    if (window.tinymce) {
        window.tinymce.remove('textarea.tinymce-editable');
        window.tinymce.remove('textarea.tinymce-readonly');
    }
});
</script>

<template>
    <Head title="Welcome" />
    <div class="flex min-h-screen flex-col items-center bg-[#FDFDFC] p-6 text-[#1b1b18] lg:justify-center lg:p-8 dark:bg-[#0a0a0a]">
        <div class="grid w-full gap-4 p-6 text-center text-white">
            <h1 class="text-2xl font-bold">Ejemplo con datos simulados</h1>
            <textarea class="tinymce-editable" v-html="editableContent"></textarea>
            <textarea class="tinymce-readonly" v-html="readonlyContent"></textarea>
        </div>
    </div>
</template>
