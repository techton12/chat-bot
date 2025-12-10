<template>
  <div class="bg-white rounded-2xl shadow-xl p-8 border border-gray-100">
    <div class="flex items-center mb-8">
      <div class="bg-primary-100 p-3 rounded-xl mr-4">
        <svg class="w-8 h-8 text-primary-600" fill="currentColor" viewBox="0 0 20 20">
          <path fill-rule="evenodd" d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zm-8-3a1 1 0 00-.867.5 1 1 0 11-1.731-1A3 3 0 0113 8a3.001 3.001 0 01-2 2.83V11a1 1 0 11-2 0v-1a1 1 0 011-1 1 1 0 100-2zm0 8a1 1 0 100-2 1 1 0 000 2z" clip-rule="evenodd"/>
        </svg>
      </div>
      <div>
        <h2 class="text-3xl font-bold text-gray-800">Frequently Asked Questions</h2>
        <p class="text-gray-600">Common questions answered instantly by our chatbot</p>
      </div>
    </div>
    
    <div class="space-y-4">
      <div 
        v-for="(faq, index) in faqs" 
        :key="index"
        class="border border-gray-200 rounded-xl hover:border-primary-300 transition-all duration-200 overflow-hidden"
        :class="{ 'bg-primary-50': activeFaq === index }"
      >
        <button
          @click="toggleFaq(index)"
          class="w-full px-6 py-4 text-left flex justify-between items-center hover:bg-gray-50 transition-colors"
        >
          <span class="font-medium text-gray-800">{{ faq.question }}</span>
          <svg 
            class="w-5 h-5 text-gray-500 transition-transform duration-200"
            :class="{ 'rotate-180': activeFaq === index }"
            fill="none" 
            stroke="currentColor" 
            viewBox="0 0 24 24"
          >
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
          </svg>
        </button>
        
        <div 
          v-show="activeFaq === index"
          class="px-6 pb-4 pt-2 border-t border-gray-200"
        >
          <p class="text-gray-600">{{ faq.answer }}</p>
          <div v-if="faq.chatExample" class="mt-3 p-3 bg-gray-50 rounded-lg border border-gray-200">
            <p class="text-sm text-gray-500 mb-1">Try asking our chatbot:</p>
            <p class="text-primary-600 font-medium">"{{ faq.chatExample }}"</p>
          </div>
        </div>
      </div>
    </div>
    
    <div class="mt-8 p-6 bg-gradient-to-r from-primary-50 to-blue-50 rounded-xl border border-primary-100">
      <div class="flex items-center">
        <svg class="w-6 h-6 text-primary-600 mr-3" fill="currentColor" viewBox="0 0 20 20">
          <path fill-rule="evenodd" d="M18 5v8a2 2 0 01-2 2h-5l-5 4v-4H4a2 2 0 01-2-2V5a2 2 0 012-2h12a2 2 0 012 2zM7 8H5v2h2V8zm2 0h2v2H9V8zm6 0h-2v2h2V8z" clip-rule="evenodd"/>
        </svg>
        <div>
          <p class="font-medium text-gray-800">More questions?</p>
          <p class="text-sm text-gray-600">Our chatbot is ready to help 24/7. Click the Messenger icon!</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const activeFaq = ref(0)

const faqs = [
  {
    question: "What are your business hours?",
    answer: "Our physical location is open Monday-Friday from 9 AM to 6 PM. However, our online services and chatbot support are available 24/7.",
    chatExample: "What time do you open tomorrow?"
  },
  {
    question: "How can I track my order?",
    answer: "You can track your order using the tracking link sent to your email, or ask our chatbot for real-time updates by providing your order number.",
    chatExample: "Where is my order #12345?"
  },
  {
    question: "What is your return policy?",
    answer: "We offer a 30-day return policy for all unused items in original packaging. Returns are free for orders over $50.",
    chatExample: "How do I return an item?"
  },
  {
    question: "Do you ship internationally?",
    answer: "Yes, we ship to over 50 countries worldwide. Shipping costs and delivery times vary by location.",
    chatExample: "Do you ship to Canada?"
  },
  {
    question: "How do I contact customer service?",
    answer: "You can reach us through our 24/7 chatbot, email at support@example.com, or request a callback during business hours.",
    chatExample: "I need to speak with a human agent"
  }
]

const toggleFaq = (index) => {
  activeFaq.value = activeFaq.value === index ? null : index
}
</script>