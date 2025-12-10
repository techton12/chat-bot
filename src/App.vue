<template>
  <div class="min-h-screen bg-gray-50">

    <!-- Header -->
    <header class="p-6 text-center bg-white shadow">
      <h1 class="text-2xl font-bold">Simple Chatbot Page</h1>
      <p class="text-gray-600">Messenger Chatbot Integration Demo</p>
    </header>

    <!-- Content -->
    <section class="max-w-3xl mx-auto mt-10 px-4">
      <h2 class="text-xl font-semibold mb-4">Frequently Asked Questions</h2>

      <!-- Render only the first FAQ item -->
      <FaqCard
        v-if="faqs && faqs.length > 0"
        :question="faqs[0].q"
        :answer="faqs[0].a"
      />
    </section>

    <!-- Messenger Chat Plugin -->
    <MessengerChat />
  </div>
</template>

<script setup>
import MessengerChat from "./components/MessengerChat.vue"
import FaqCard from "./components/faqCard.vue"

const faqs = [
  { q: "How do I contact support?", a: "Click the Messenger button in the bottom right corner." },
  { q: "Are responses automated?", a: "Yes, replies come from your Facebook Page bot settings." },
  { q: "Is this website collecting data?", a: "No. All chats go directly through Messenger." }
]
</script>
