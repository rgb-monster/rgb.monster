<script>
    import {useStoryblokApi, useStoryblokBridge} from "@storyblok/vue";

    // Inlined at build time into this page's own chunk only, so the public pages never carry the preview token
    let previewToken = __STORYBLOK_PREVIEW_TOKEN__;

    export default {
        setup() {
            useHead({
                title: "Preview - RGB Monster",
                meta: [{name: "robots", content: "noindex, nofollow"}],
            });
        },

        data() {
            return {
                story: null,
                notFound: false,
            };
        },

        computed: {
            slug() {
                let slugParts = this.$route.params.slug || [];
                return slugParts.join("/").replace(/^\/+|\/+$/g, "") || "home";
            },
        },

        methods: {
            async fetchDraft() {
                try {
                    let response = await useStoryblokApi().get(`cdn/stories/${this.slug}`, {
                        version: "draft",
                        token: previewToken,
                    });
                    this.story = response.data.story;
                } catch (error) {
                    this.notFound = true;
                    return;
                }

                useStoryblokBridge(this.story.id, updatedStory => {
                    this.story = updatedStory;
                });
            },
        },

        mounted() {
            this.fetchDraft();
        },
    };
</script>

<template>
    <StoryblokComponent v-if="story" :blok="story.content" />
    <p v-else-if="notFound" class="preview-missing">Storyblok has no story at “{{ slug }}”.</p>
</template>

<style>
    .preview-missing {
        padding: 4em 1em;
        text-align: center;
    }
</style>
