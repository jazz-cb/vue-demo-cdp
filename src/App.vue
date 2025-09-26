<template>
  <div id="app">
    <h1>CDP Core SDK Initialization</h1>
    
    <div v-if="!userSignedIn && status === 'initializing'" class="auth-form">
      <h3>Sign In</h3>
      <div class="input-group">
        <label for="email">Email:</label>
        <input 
          id="email"
          v-model="email" 
          type="email" 
          placeholder="Enter your email"
          :disabled="emailSent"
        />
      </div>
      <button @click="sendEmail" :disabled="!email || emailSent">Send OTP</button>
      
      <div v-if="emailSent" class="input-group">
        <label for="otp">OTP:</label>
        <input 
          id="otp"
          v-model="otp" 
          type="text" 
          placeholder="Enter OTP"
          maxlength="6"
        />
        <button @click="verifyOTP" :disabled="!otp">Verify OTP</button>
      </div>
    </div>
    
    <p v-if="status === 'initializing' && !emailSent">Please enter your email to continue...</p>
    <p v-else-if="status === 'success'" style="color: green;">✅ CDP Core SDK initialized successfully!</p>
    <p v-else-if="status === 'error'" style="color: red;">❌ Error initializing CDP Core SDK</p>

    <div v-if="userSignedIn" style="margin-top: 20px;">
      <button @click="handleSignOut" class="sign-out-btn">Sign Out</button>
    </div>

    <div v-if="currentChain" style="margin-top: 20px; padding: 15px; background-color: #e7f3ff; border: 1px solid #b3d9ff; border-radius: 4px;">
      <h4 style="margin-top: 0; color: #004085;">🔗 Network</h4>
      <p style="margin: 5px 0; font-weight: bold;">Current Chain: {{ currentChain }}</p>
      <div style="margin-top: 10px;">
        <button @click="switchChain(8453)" class="chain-btn" :disabled="currentChain === 'Base Mainnet'">
          Switch to Base Mainnet
        </button>
        <button @click="switchChain(84532)" class="chain-btn" :disabled="currentChain === 'Base Sepolia'">
          Switch to Base Sepolia
        </button>
      </div>
    </div>

    <div v-if="signedMessage" style="margin-top: 20px; padding: 15px; background-color: #f8f9fa; border: 1px solid #dee2e6; border-radius: 4px;">
      <h4 style="margin-top: 0; color: #28a745;">✅ Signed Message</h4>
      <p style="margin: 5px 0; font-weight: bold;">Message: "{{ messageToSign }}"</p>
      <p style="margin: 5px 0; font-size: 12px; font-family: monospace; word-break: break-all; color: #6c757d;">
        <strong>Signature:</strong> {{ signedMessage }}
      </p>
    </div>

    <p v-if="errorMessage" style="color: red; font-family: monospace;">{{ errorMessage }}</p>
    <p style="margin-top: 20px; font-size: 14px; color: #666;">Check the browser console for detailed logs.</p>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { Buffer } from 'buffer'
import {initialize, createCDPEmbeddedWallet, isSignedIn, getCurrentUser, signInWithEmail, verifyEmailOTP, signOut} from "@coinbase/cdp-core"
import { base, baseSepolia } from "viem/chains";
import { http } from "viem"

// Make Buffer available globally
window.Buffer = Buffer

const status = ref('initializing')
const errorMessage = ref('')
const email = ref('')
const otp = ref('')
const emailSent = ref(false)
const userSignedIn = ref(false)
const signedMessage = ref('')
const messageToSign = ref('')
const currentChain = ref('')
let authFlowId = null
let provider = null

const generateRandomMessage = () => {
  const messages = [
    "Welcome to CDP Embedded Vue Demo app!",
    "Signing this message proves wallet ownership",
    "Random message #" + Math.floor(Math.random() * 10000),
  ]
  return messages[Math.floor(Math.random() * messages.length)]
}

const switchChain = async (chainId) => {
  if (!provider) {
    errorMessage.value = 'Provider not initialized'
    return
  }

  try {
    await provider.request({
      method: 'wallet_switchEthereumChain',
      params: [{ chainId: `0x${chainId.toString(16)}` }],
    })
    currentChain.value = getChainName(chainId)
    console.log(`Switched to chain: ${currentChain.value}`)
  } catch (error) {
    console.error('Failed to switch chain:', error)
    errorMessage.value = 'Failed to switch chain: ' + (error.message || 'Unknown error')
  }
}

const getChainName = (chainId) => {
  switch (chainId) {
    case 8453: return 'Base Mainnet'
    case 84532: return 'Base Sepolia'
    default: return `Chain ${chainId}`
  }
}

const getCurrentChain = async () => {
  if (!provider) return

  try {
    const chainId = await provider.request({ method: 'eth_chainId' })
    const chainIdNumber = parseInt(chainId, 16)
    currentChain.value = getChainName(chainIdNumber)
  } catch (error) {
    console.error('Failed to get current chain:', error)
  }
}

const sendEmail = async () => {
  try {
    console.log('Sending OTP to:', email.value)
    const authResult = await signInWithEmail({
      email: email.value
    });
    authFlowId = authResult.flowId
    emailSent.value = true
    console.log('OTP sent successfully')
  } catch (error) {
    console.error('Failed to send OTP:', error)
    errorMessage.value = 'Failed to send OTP: ' + (error.message || 'Unknown error')
  }
}

const verifyOTP = async () => {
  try {
    console.log('Verifying OTP:', otp.value)
    const verifyResult = await verifyEmailOTP({
      flowId: authFlowId,
      otp: otp.value
    });
    console.log('OTP verified successfully, user:', verifyResult.user)
    userSignedIn.value = true
    // Continue with wallet initialization
    await continueInitialization()
  } catch (error) {
    console.error('Failed to verify OTP:', error)
    errorMessage.value = 'Failed to verify OTP: ' + (error.message || 'Unknown error')
  }
}

const handleSignOut = async () => {
  try {
    console.log('Signing out...')
    await signOut()
    console.log('Sign out successful')

    // Reset application state
    userSignedIn.value = false
    status.value = 'initializing'
    email.value = ''
    otp.value = ''
    emailSent.value = false
    authFlowId = null
    errorMessage.value = ''
    signedMessage.value = ''
    currentChain.value = ''
    provider = null
    // Generate new random message for next sign in
    messageToSign.value = generateRandomMessage()

  } catch (error) {
    console.error('Failed to sign out:', error)
    errorMessage.value = 'Failed to sign out: ' + (error.message || 'Unknown error')
  }
}

const continueInitialization = async () => {
  try {
    console.log('CDP Core SDK initialized successfully!')
    status.value = 'success'

    const user = await getCurrentUser();

    const wallet = createCDPEmbeddedWallet({
      chains:[base, baseSepolia],
      transports: {
        [base.id]: http(),
        [baseSepolia.id]: http()
      }
    });
    provider = wallet.provider;

    // Get current chain
    await getCurrentChain()

    // Request account access
    const accounts = await provider.request({
      method: "eth_requestAccounts"
    });

    // Sign a message
    const messageHex = '0x' + Buffer.from(messageToSign.value, 'utf8').toString('hex')
    const signature = await provider.request({
      method: "personal_sign",
      params: [
        messageHex,
        user.evmAccounts[0]]
    });
    console.log("signature: ", signature)
    signedMessage.value = signature

    // Listen for connection and chain change events
    provider.on("connect", (connectInfo) => {
      console.log("Connected to chain:", connectInfo.chainId);
      getCurrentChain()
    });

    provider.on("chainChanged", (chainId) => {
      console.log("Chain changed to:", chainId);
      getCurrentChain()
    });

    provider.on("disconnect", () => {
      console.log("Disconnected from wallet");
      currentChain.value = ''
    });
  } catch (error) {
    console.error('Failed to continue initialization:', error)
    status.value = 'error'
    errorMessage.value = error.message || 'Unknown error occurred'
  }
}

const initializeCDP = async () => {
  try {
    console.log('Starting CDP Core SDK initialization...')

    const config = {
      projectId: import.meta.env.VITE_CDP_PROJECT_ID,
    }

    console.log('Config:', config)

    await initialize(config)
    console.log('CDP Core SDK initialized successfully')

    // Check if user is already signed in
    userSignedIn.value = await isSignedIn()
    console.log('User signed in status:', userSignedIn.value)

    if (userSignedIn.value) {
      console.log('User is already authenticated, proceeding with wallet initialization')
      const loggedInUser = await getCurrentUser();
      console.log('user ', loggedInUser)
      await continueInitialization()
    } else {
      console.log('User not authenticated, showing sign-in form')
    }

  } catch (error) {
    console.error('Failed to initialize CDP Core SDK:', error)
    status.value = 'error'
    errorMessage.value = error.message || 'Unknown error occurred'
  }
}

onMounted(() => {
  // Generate random message on page load
  messageToSign.value = generateRandomMessage()
  initializeCDP()
})
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
  padding: 20px;
}

h1 {
  margin-bottom: 20px;
}

p {
  margin: 10px 0;
}

.auth-form {
  max-width: 400px;
  margin: 0 auto;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 8px;
  background-color: #f9f9f9;
}

.input-group {
  margin: 15px 0;
  text-align: left;
}

.input-group label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
}

.input-group input {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 16px;
}

.input-group button {
  margin-top: 10px;
  padding: 10px 20px;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
}

.input-group button:disabled {
  background-color: #6c757d;
  cursor: not-allowed;
}

.input-group button:not(:disabled):hover {
  background-color: #0056b3;
}

.sign-out-btn {
  margin-top: 15px;
  padding: 10px 20px;
  background-color: #dc3545;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
}

.sign-out-btn:hover {
  background-color: #c82333;
}

.chain-btn {
  margin: 5px 10px 5px 0;
  padding: 8px 16px;
  background-color: #0052ff;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.chain-btn:disabled {
  background-color: #6c757d;
  cursor: not-allowed;
}

.chain-btn:not(:disabled):hover {
  background-color: #003ecc;
}
</style>
