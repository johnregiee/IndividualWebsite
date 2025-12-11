<script setup lang="ts">
import { Link } from '@inertiajs/vue3';
import { ref } from 'vue';

const isMenuOpen = ref(false);

const toggleMenu = () => {
    isMenuOpen.value = !isMenuOpen.value;
};
</script>

<template>
    <div class="min-h-screen bg-gray-50">
        <!-- Navigation -->
        <nav class="bg-white shadow-md">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex justify-between items-center h-16">
                    <!-- Logo -->
                    <div class="flex-shrink-0">
                        <Link href="/" class="text-2xl font-bold text-indigo-600">
                            TechSolutions
                        </Link>
                    </div>

                    <!-- Desktop Navigation -->
                    <div class="hidden md:block">
                        <div class="ml-10 flex items-baseline space-x-4">
                            <Link
                                href="/"
                                class="px-3 py-2 rounded-md text-sm font-medium text-gray-700 hover:text-indigo-600 hover:bg-gray-100 transition"
                                :class="{ 'text-indigo-600 bg-gray-100': $page.url === '/' }"
                            >
                                Home
                            </Link>
                            <Link
                                href="/products"
                                class="px-3 py-2 rounded-md text-sm font-medium text-gray-700 hover:text-indigo-600 hover:bg-gray-100 transition"
                                :class="{ 'text-indigo-600 bg-gray-100': $page.url.startsWith('/products') }"
                            >
                                Products & Services
                            </Link>
                            <Link
                                href="/about"
                                class="px-3 py-2 rounded-md text-sm font-medium text-gray-700 hover:text-indigo-600 hover:bg-gray-100 transition"
                                :class="{ 'text-indigo-600 bg-gray-100': $page.url.startsWith('/about') }"
                            >
                                About Us
                            </Link>
                            <Link
                                href="/contact"
                                class="px-3 py-2 rounded-md text-sm font-medium text-gray-700 hover:text-indigo-600 hover:bg-gray-100 transition"
                                :class="{ 'text-indigo-600 bg-gray-100': $page.url.startsWith('/contact') }"
                            >
                                Contact
                            </Link>
                        </div>
                    </div>

                    <!-- Mobile menu button -->
                    <div class="md:hidden">
                        <button
                            @click="toggleMenu"
                            class="inline-flex items-center justify-center p-2 rounded-md text-gray-700 hover:text-indigo-600 hover:bg-gray-100 focus:outline-none focus:ring-2 focus:ring-inset focus:ring-indigo-500"
                        >
                            <svg
                                class="h-6 w-6"
                                fill="none"
                                viewBox="0 0 24 24"
                                stroke="currentColor"
                            >
                                <path
                                    v-if="!isMenuOpen"
                                    stroke-linecap="round"
                                    stroke-linejoin="round"
                                    stroke-width="2"
                                    d="M4 6h16M4 12h16M4 18h16"
                                />
                                <path
                                    v-else
                                    stroke-linecap="round"
                                    stroke-linejoin="round"
                                    stroke-width="2"
                                    d="M6 18L18 6M6 6l12 12"
                                />
                            </svg>
                        </button>
                    </div>
                </div>
            </div>

            <!-- Mobile Navigation -->
            <div v-show="isMenuOpen" class="md:hidden">
                <div class="px-2 pt-2 pb-3 space-y-1 sm:px-3 bg-white border-t">
                    <Link
                        href="/"
                        class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-indigo-600 hover:bg-gray-100"
                        @click="isMenuOpen = false"
                    >
                        Home
                    </Link>
                    <Link
                        href="/products"
                        class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-indigo-600 hover:bg-gray-100"
                        @click="isMenuOpen = false"
                    >
                        Products & Services
                    </Link>
                    <Link
                        href="/about"
                        class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-indigo-600 hover:bg-gray-100"
                        @click="isMenuOpen = false"
                    >
                        About Us
                    </Link>
                    <Link
                        href="/contact"
                        class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-indigo-600 hover:bg-gray-100"
                        @click="isMenuOpen = false"
                    >
                        Contact
                    </Link>
                </div>
            </div>
        </nav>

        <!-- Main Content -->
        <main>
            <slot />
        </main>

        <!-- Footer -->
        <footer class="bg-gray-800 text-white mt-16">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
                <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                    <div>
                        <h3 class="text-lg font-semibold mb-4">TechSolutions</h3>
                        <p class="text-gray-400 text-sm">
                            Empowering businesses with innovative technology solutions.
                        </p>
                    </div>
                    <div>
                        <h4 class="font-semibold mb-4">Quick Links</h4>
                        <ul class="space-y-2 text-sm">
                            <li>
                                <Link href="/" class="text-gray-400 hover:text-white">Home</Link>
                            </li>
                            <li>
                                <Link href="/products" class="text-gray-400 hover:text-white">Products</Link>
                            </li>
                            <li>
                                <Link href="/about" class="text-gray-400 hover:text-white">About</Link>
                            </li>
                            <li>
                                <Link href="/contact" class="text-gray-400 hover:text-white">Contact</Link>
                            </li>
                        </ul>
                    </div>
                    <div>
                        <h4 class="font-semibold mb-4">Services</h4>
                        <ul class="space-y-2 text-sm text-gray-400">
                            <li>Web Development</li>
                            <li>Cloud Solutions</li>
                            <li>Consulting</li>
                            <li>Support</li>
                        </ul>
                    </div>
                    <div>
                        <h4 class="font-semibold mb-4">Contact Info</h4>
                        <ul class="space-y-2 text-sm text-gray-400">
                            <li>Email: info@techsolutions.com</li>
                            <li>Phone: +1 (555) 123-4567</li>
                            <li>Address: 123 Tech Street</li>
                        </ul>
                    </div>
                </div>
                <div class="mt-8 pt-8 border-t border-gray-700 text-center text-sm text-gray-400">
                    <p>&copy; {{ new Date().getFullYear() }} TechSolutions. All rights reserved.</p>
                </div>
            </div>
        </footer>
    </div>
</template>

