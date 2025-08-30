il ya un probleme? 

<template>
  <div class="bg-white rounded-lg   shadow p-3 grid md:grid-cols-2 gap-6">
    <div class=" my-8 mx-6">
      <div class="flex items-center gap-2 mb-6">
        <div class="w-4 h-4 bg-blue-600 rounded-full"></div>
        <span class="font-semibold text-lg">Coht</span>
      </div>

      <h2 class="text-sm font-medium text-gray-600 mb-3">Customer Information</h2>
      <form @submit.prevent="handleSubmit" class="">
       <div class="border border-[#cbc3c3] rounded-lg p-4 space-y-4">
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-sm text-gray-700 mb-1">Nom:</label>
            <input
              v-model="form.nom"
              type="text"
              placeholder="Entrez votre nom"
              class="w-full border border-[#cbc3c3] rounded-md px-3 py-2 text-sm outline-none"
              :class="{'border-red-500': errors.nom}"
            />
            <p v-if="errors.nom" class="text-red-500 text-xs mt-1">{{ errors.nom }}</p>
          </div>
          <div>
            <label class="block text-sm text-gray-700 mb-1">Prénom:</label>
            <input
              v-model="form.prenom"
              type="text"
              placeholder="Entrez votre prénom"
              class="w-full border border-[#cbc3c3] rounded-md px-3 py-2 text-sm outline-none"
              :class="{'border-red-500': errors.prenom}"
            />
            <p v-if="errors.prenom" class="text-red-500 text-xs mt-1">{{ errors.prenom }}</p>
          </div>
        </div>

        <div class="flex flex-col gap-3">
          <div>
            <label class="block text-sm text-gray-700 mb-1">Email:</label>
            <input
              v-model="form.email"
              type="email"
              placeholder="Entrez votre email"
              class="w-full border border-[#cbc3c3] rounded-md px-3 py-2 text-sm outline-none"
              :class="{'border-red-500': errors.email}"
            />
            <p v-if="errors.email" class="text-red-500 text-xs mt-1">{{ errors.email }}</p>
          </div>
          <div>
            <label class="block text-sm text-gray-700 mb-1">Téléphone:</label>
            <input
              v-model="form.tel"
              type="tel"
              placeholder="Ex: +237 699 99 99 99"
              class="w-full border border-[#cbc3c3] rounded-md px-3 py-2 text-sm outline-none"
              :class="{'border-red-500': errors.tel}"
            />
            <p v-if="errors.tel" class="text-red-500 text-xs mt-1">{{ errors.tel }}</p>
          </div>
        </div>

        <div>
          <label class="block text-sm text-gray-700 mb-1">Quartier:</label>
          <input
            v-model="form.quartier"
            type="text"
            placeholder="Entrez votre quartier"
            class="w-full border border-[#cbc3c3] rounded-md px-3 py-2 text-sm outline-none"
            :class="{'border-red-500': errors.quartier}"
          />
          <p v-if="errors.quartier" class="text-red-500 text-xs mt-1">{{ errors.quartier }}</p>
        </div></div>
        <button
          type="submit"
          class="mt-6 w-full bg-blue-600 hover:bg-blue-700 text-white rounded-lg py-3 font-medium"
        >
          Inscrivez Vous
        </button> 
      </form>
     
    </div>

    <div class="bg-gray-50 rounded-md p-10 flex flex-col justify-between">
      <div>
        <div class="flex flex-col justify-center gap-3 pb-8 items-center border-b border-b-[#cbc3c3]">
          <p class="text-sm text-gray-600">Total amount</p>
          <h1 class="text-3xl font-bold text-blue-600 ">$160.<span class=" text-blue-200">76</span></h1>
          <p class="text-xs text-green-600"> Secure Payment</p>
        </div>
        <h2 class="text-sm font-medium text-gray-600 mt-6 mb-3">Order Summary</h2>
        <div class="space-y-2 text-sm">
          <div class="flex justify-between border-b border-b-[#cbc3c3]  ">
            <p class=" mb-2">Nike Dunk High Retro <br/><span class="text-gray-600 text-xs">Size US 7</span></p>
            <span>$149.00</span>
          </div>
          <div class=" flex flex-col gap-2">
          <div class="flex justify-between  ">
            <span>Subtotal</span>
            <span>$149.00</span>
          </div>
          <div class="flex justify-between ">
            <span>Shipping</span>
            <span>$11.76</span>
          </div>
          </div>
        </div>
      </div>
      <div class="flex justify-between border-t border-t-[#cbc3c3] pt-4 mt-4 font-medium">
        <span>Total</span>
        <span class="text-blue-600">$160.76</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive, ref } from "vue";

const form = reactive({
  nom: "",
  prenom: "",
  email: "",
  tel: "",
  quartier: ""
});

const errors = reactive({});

const handleSubmit = () => {
  Object.keys(errors).forEach(k => (errors[k] = "")); 
  let valid = true;

  if (!form.nom) {
    errors.nom = "Le nom est requis.";
    valid = false;
  }
  if (!form.prenom) {
    errors.prenom = "Le prénom est requis.";
    valid = false;
  }
  if (!form.email) {
    errors.email = "L'email est requis.";
    valid = false;
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)) {
    errors.email = "Email invalide.";
    valid = false;
  }
  if (!form.tel) {
    errors.tel = "Le téléphone est requis.";
    valid = false;
  } else if (!/^\+?\d{6,15}$/.test(form.tel.replace(/\s/g, ""))) {
    errors.tel = "Numéro invalide.";
    valid = false;
  }
  if (!form.quartier) {
    errors.quartier = "Le quartier est requis.";
    valid = false;
  }

  if (valid) {
    alert(" Formulaire valide");
    
  }
};
</script>
