<script setup lang="ts">
import { Head, Link } from '@inertiajs/vue3';
import Layout from '../components/Layout.vue';

const products = [
    {
        id: 1,
        title: 'Web Development',
        description: 'Custom web applications built with modern frameworks and best practices',
        features: ['Responsive Design', 'SEO Optimized', 'Fast Performance'],
        price: 'Starting at $5,000',
    },
    {
        id: 2,
        title: 'Cloud Solutions',
        description: 'Scalable cloud infrastructure and migration services',
        features: ['AWS/Azure/GCP', 'Auto Scaling', 'Cost Optimization'],
        price: 'Custom Pricing',
    },
    {
        id: 3,
        title: 'Mobile Apps',
        description: 'Native and cross-platform mobile applications',
        features: ['iOS & Android', 'Cross-Platform', 'App Store Optimization'],
        price: 'Starting at $8,000',
    },
    {
        id: 4,
        title: 'Consulting Services',
        description: 'Expert technology consulting to guide your digital transformation',
        features: ['Strategy Planning', 'Architecture Review', 'Best Practices'],
        price: '$200/hour',
    },
    {
        id: 5,
        title: 'Maintenance & Support',
        description: 'Ongoing maintenance and 24/7 support for your applications',
        features: ['Bug Fixes', 'Updates', 'Monitoring'],
        price: 'Starting at $500/month',
    },
    {
        id: 6,
        title: 'E-Commerce Solutions',
        description: 'Complete online store solutions with payment integration',
        features: ['Payment Gateway', 'Inventory Management', 'Analytics'],
        price: 'Starting at $10,000',
    },
];
</script>

<template>
    <Head title="Products & Services - TechSolutions" />
    <Layout>
        <!-- Hero Section -->
        <section class="bg-gradient-to-r from-indigo-600 to-purple-600 text-white py-16">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
                <h1 class="text-4xl md:text-5xl font-bold mb-4">
                    Products & Services
                </h1>
                <p class="text-xl text-indigo-100">
                    Comprehensive technology solutions tailored to your needs
                </p>
            </div>
        </section>

        <!-- Products Grid -->
        <section class="py-16 bg-white">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                    <div
                        v-for="product in products"
                        :key="product.id"
                        class="bg-white border border-gray-200 rounded-lg shadow-md hover:shadow-xl transition p-6"
                    >
                        <h3 class="text-2xl font-bold mb-3 text-gray-800">
                            {{ product.title }}
                        </h3>
                        <p class="text-gray-600 mb-4">
                            {{ product.description }}
                        </p>
                        <ul class="mb-4 space-y-2">
                            <li
                                v-for="feature in product.features"
                                :key="feature"
                                class="flex items-center text-sm text-gray-700"
                            >
                                <svg class="w-5 h-5 text-indigo-600 mr-2" fill="currentColor" viewBox="0 0 20 20">
                                    <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd" />
                                </svg>
                                {{ feature }}
                            </li>
                        </ul>
                        <div class="border-t pt-4 mt-4">
                            <p class="text-lg font-semibold text-indigo-600 mb-4">
                                {{ product.price }}
                            </p>
                            <Link
                                href="/contact"
                                class="block w-full text-center bg-indigo-600 text-white px-4 py-2 rounded-lg hover:bg-indigo-700 transition"
                            >
                                Get Quote
                            </Link>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- CTA Section -->
        <section class="bg-gray-100 py-16">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
                <h2 class="text-3xl font-bold mb-4 text-gray-800">
                    Need a Custom Solution?
                </h2>
                <p class="text-xl text-gray-600 mb-8">
                    We can create a tailored solution that fits your specific requirements
                </p>
                <Link
                    href="/contact"
                    class="inline-block bg-indigo-600 text-white px-8 py-3 rounded-lg font-semibold hover:bg-indigo-700 transition shadow-lg"
                >
                    Schedule a Consultation
                </Link>
            </div>
        </section>
    </Layout>
</template>

