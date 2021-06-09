<template>
    <div class="">
        <iframe 
            src="https://fullbody.readyplayer.me/" 
            v-bind:class="{'hidden': isHidden }"
            class="w-screen h-screen"        
        ></iframe>
    </div>
</template>

<script>

export default {
    data: () => ({
        isHidden: false,
    }),

    mounted() {
        window.addEventListener("message", this.recieveAvatar)
    },

    beforeDestroy() {
        window.removeEventListener('message', this.recieveAvatar)
    },

    methods: {
        recieveAvatar(event) {
            if (event.origin !== "https://fullbody.readyplayer.me")
                return;
            this.isHidden = true
            this.storeModelURL(event.data)
            console.log("This is the store value" + event.data)
            this.$router.push("/showcase")
        },

        storeModelURL(url) {
            localStorage.setItem("AVATAR_URL", url)
        }
    }
}
</script>