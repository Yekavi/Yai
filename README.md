package com.yai.app

import android.content.Context
import android.speech.RecognizerIntent
import android.speech.SpeechRecognizer
import android.speech.tts.TextToSpeech
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import kotlinx.coroutines.launch
import java.util.*

class ChatViewModel : ViewModel() {

    val messages = mutableListOf<Message>()
    private var tts: TextToSpeech? = null

    // Send message to OpenAI
    fun sendMessage(userText: String, onResponse: (String) -> Unit) {
        messages.add(Message("user", userText))

        viewModelScope.launch {
            try {
                val request = ChatRequest(
                    messages = listOf
