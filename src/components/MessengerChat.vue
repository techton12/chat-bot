<!-- src/components/MessengerChat.vue -->
<template>
  <div
    id="fb-customer-chat"
    class="fb-customerchat"
    data-page_id="61565942249160"
    data-attribution="biz_inbox"
    data-theme_color="#0a7cff">
  </div>
</template>

<script setup>
import { onMounted } from "vue"

onMounted(() => {
  // Set up the callback first
  window.fbAsyncInit = function () {
    FB.init({
      appId: "YOUR_APP_ID", // Optional for customer chat
      xfbml: true,
      version: "v19.0",
    })
  }

  // Then load the SDK script
  if (!document.getElementById("facebook-jssdk")) {
    const script = document.createElement("script")
    script.id = "facebook-jssdk"
    script.src = "https://connect.facebook.net/en_US/sdk/xfbml.customerchat.js"
    script.async = true
    script.defer = true
    document.body.appendChild(script)
  }
})
</script>
