<script setup lang="ts">
import { Head } from '@inertiajs/vue3';
import Layout from '../components/Layout.vue';

const stats = [
    { number: '500+', label: 'Projects Completed' },
    { number: '200+', label: 'Happy Clients' },
    { number: '50+', label: 'Team Members' },
    { number: '10+', label: 'Years Experience' },
];

const values = [
    {
        title: 'Innovation',
        description: 'We stay ahead of the curve with the latest technologies and methodologies.',
    },
    {
        title: 'Quality',
        description: 'We deliver exceptional quality in every project, ensuring long-term success.',
    },
    {
        title: 'Integrity',
        description: 'We build trust through transparency, honesty, and ethical practices.',
    },
    {
        title: 'Collaboration',
        description: 'We work closely with our clients as partners in their success.',
    },
];
</script>

<template>
    <Head title="About Us - TechSolutions" />
    <Layout>
        <!-- Hero Section -->
        <section class="bg-gradient-to-r from-indigo-600 to-purple-600 text-white py-16">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
                <h1 class="text-4xl md:text-5xl font-bold mb-4">
                    About TechSolutions
                </h1>
                <p class="text-xl text-indigo-100">
                    Leading the way in innovative technology solutions
                </p>
            </div>
        </section>

        <!-- Story Section -->
        <section class="py-16 bg-white">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="grid grid-cols-1 md:grid-cols-2 gap-12 items-center">
                    <div>
                        <h2 class="text-3xl font-bold mb-6 text-gray-800">
                            Our Story
                        </h2>
                        <p class="text-gray-600 mb-4 text-lg leading-relaxed">
                            Founded in 2014, TechSolutions began with a simple mission: to help businesses
                            leverage technology to achieve their goals. What started as a small team of passionate
                            developers has grown into a trusted partner for companies worldwide.
                        </p>
                        <p class="text-gray-600 mb-4 text-lg leading-relaxed">
                            Over the years, we've helped hundreds of businesses transform their digital presence,
                            streamline operations, and reach new heights. Our commitment to excellence and innovation
                            has earned us recognition as a leader in the technology solutions industry.
                        </p>
                        <p class="text-gray-600 text-lg leading-relaxed">
                            Today, we continue to push boundaries, exploring new technologies and methodologies to
                            deliver solutions that not only meet but exceed our clients' expectations.
                        </p>
                    </div>
                    <div class="bg-gray-100 rounded-lg p-8">
                        <div class="grid grid-cols-2 gap-6">
                            <div
                                v-for="stat in stats"
                                :key="stat.label"
                                class="text-center"
                            >
                                <div class="text-4xl font-bold text-indigo-600 mb-2">
                                    {{ stat.number }}
                                </div>
                                <div class="text-gray-600">
                                    {{ stat.label }}
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Values Section -->
        <section class="py-16 bg-gray-50">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <h2 class="text-3xl font-bold text-center mb-12 text-gray-800">
                    Our Core Values
                </h2>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
                    <div
                        v-for="value in values"
                        :key="value.title"
                        class="bg-white p-6 rounded-lg shadow-md hover:shadow-lg transition"
                    >
                        <h3 class="text-xl font-semibold mb-3 text-indigo-600">
                            {{ value.title }}
                        </h3>
                        <p class="text-gray-600">
                            {{ value.description }}
                        </p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Team Section -->
        <section class="py-16 bg-white">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <h2 class="text-3xl font-bold text-center mb-12 text-gray-800">
                    Our Team
                </h2>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                    <div class="text-center">
                        <div class="bg-indigo-100 w-32 h-32 rounded-full mx-auto mb-4 flex items-center justify-center">
                            <svg class="w-16 h-16 text-indigo-600" fill="currentColor" viewBox="0 0 20 20">
                                <path fill-rule="evenodd" d="M10 9a3 3 0 100-6 3 3 0 000 6zm-7 9a7 7 0 1114 0H3z" clip-rule="evenodd" />
                            </svg>
                        </div>
                        <h3 class="text-xl font-semibold mb-2 text-gray-800">Sarah Johnson</h3>
                        <p class="text-indigo-600 mb-2">CEO & Founder</p>
                        <p class="text-gray-600 text-sm">
                            Visionary leader with 15+ years in tech
                        </p>
                    </div>
                    <div class="text-center">
                        <div class="bg-indigo-100 w-32 h-32 rounded-full mx-auto mb-4 flex items-center justify-center">
                            <svg class="w-16 h-16 text-indigo-600" fill="currentColor" viewBox="0 0 20 20">
                                <path fill-rule="evenodd" d="M10 9a3 3 0 100-6 3 3 0 000 6zm-7 9a7 7 0 1114 0H3z" clip-rule="evenodd" />
                            </svg>
                        </div>
                        <h3 class="text-xl font-semibold mb-2 text-gray-800">Michael Chen</h3>
                        <p class="text-indigo-600 mb-2">CTO</p>
                        <p class="text-gray-600 text-sm">
                            Expert in cloud architecture and DevOps
                        </p>
                    </div>
                    <div class="text-center">
                        <div class="bg-indigo-100 w-32 h-32 rounded-full mx-auto mb-4 flex items-center justify-center">
                            <svg class="w-16 h-16 text-indigo-600" fill="currentColor" viewBox="0 0 20 20">
                                <path fill-rule="evenodd" d="M10 9a3 3 0 100-6 3 3 0 000 6zm-7 9a7 7 0 1114 0H3z" clip-rule="evenodd" />
                            </svg>
                        </div>
                        <h3 class="text-xl font-semibold mb-2 text-gray-800">Emily Rodriguez</h3>
                        <p class="text-indigo-600 mb-2">Head of Design</p>
                        <p class="text-gray-600 text-sm">
                            Creative director with award-winning designs
                        </p>
                    </div>
                </div>
            </div>
        </section>
    </Layout>
</template>

