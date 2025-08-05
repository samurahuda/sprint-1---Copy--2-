<script lang="ts">
    import { supabase } from '$lib/supabaseClient';
    import { onMount } from 'svelte';

    let wishlistItems: any[] = [];
    let loading = true;
    const buyerId = 'demo-buyer-123'; // Replace with auth user

    onMount(async () => {
        const { data } = await supabase
            .from('wishlist')
            .select(`product_id, listings(*)`)
            .eq('user_id', buyerId);

        if (data) wishlistItems = data.map(entry => entry.listings);
        loading = false;
    });
</script>

<div class="p-6">
    <h2 class="text-3xl font-bold mb-6 text-pink-600">❤️ Your Wishlist</h2>

    {#if loading}
        <p>Loading wishlist...</p>
    {:else if wishlistItems.length === 0}
        <p class="text-gray-500 italic">No items in wishlist yet.</p>
    {:else}
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            {#each wishlistItems as item}
                <a href={`/product/${item.id}`} class="block">
                    <div class="border rounded p-4 shadow hover:shadow-lg transition bg-white">
                        {#if item.image_url}
                            <img src={item.image_url} alt={item.title} class="w-full h-40 object-cover rounded mb-3" />
                        {/if}
                        <h3 class="font-semibold text-lg">{item.title}</h3>
                        <p class="truncate">{item.description}</p>
                        <p class="text-green-600 font-bold">৳ {item.price}</p>
                        <p class="italic text-sm text-gray-500">{item.category}</p>
                    </div>
                </a>
            {/each}
        </div>
    {/if}
</div>
