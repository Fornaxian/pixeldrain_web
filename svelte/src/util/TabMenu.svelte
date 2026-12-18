<script lang="ts" module>
export type Tab = {
	path: string,
	title: string,
	icon: string,
	component?: Component,
	hidden?: boolean,
	hide_background?: boolean,
	hide_frame?: boolean,
	subpages?: Tab[],
}
</script>
<script lang="ts">
import { onMount, type Component } from "svelte";
import Footer from "layout/Footer.svelte";

let { title = "", pages = [] }: {
	title?: string;
	pages?: Tab[];
} = $props();

const navigate = (page: Tab) => {
	window.history.pushState({}, window.document.title, page.path)
	get_page()
}

const get_page = () => {
	current_page = null
	current_subpage = null

	for (const page of pages) {
		if (window.location.pathname.endsWith(page.path)) {
			current_page = page
		}

		if (page.subpages) {
			page.subpages.forEach(subpage => {
				if (window.location.pathname.endsWith(subpage.path)) {
					current_page = page
					current_subpage = subpage
				}
			})
		}
	}

	// If no page is active, default to home
	if (!current_page) {
		current_page = pages[0]
	}

	// If no subpage is active, default to the first subpage, if there are any
	if (!current_subpage && current_page.subpages) {
		current_subpage = current_page.subpages[0]
	}

	title = current_subpage === null ? current_page.title : current_subpage.title
	window.document.title = title+" ~ pixeldrain"

	console.debug("Page", current_page)
	console.debug("Subpage", current_subpage)
}

let current_page: Tab = $state.raw(null)
let current_subpage: Tab = $state.raw(null)

onMount(() => get_page())
</script>

<svelte:window onpopstate={get_page} />

{#if current_page !== null && current_page.hide_frame !== true}
	<header>
		<h1>{title}</h1>

		<!-- A hidden page is not in the menu, so the menu has nothing to
		highlight. It's a page of its own, like the OAuth approval page -->
		{#if !current_page.hidden}
			<div class="tab_bar">
				{#each pages as page}
					{#if !page.hidden}
						<a class="button"
							href="{page.path}"
							class:button_highlight={page.path === current_page.path}
							onclick={e => {e.preventDefault(); navigate(page)}}>
							<i class="icon i_{page.icon}"></i>
							<span>{page.title}</span>
						</a>
					{/if}
				{/each}
			</div>
		{/if}
	</header>
{/if}

{#if current_page !== null}
	<div id="page_content" class:page_content={current_page.hide_background !== true}>
		{#if current_page.subpages}
			<div class="tab_bar submenu">
				{#each current_page.subpages as page}
					{#if !page.hidden}
						<a class="button"
							href="{page.path}"
							class:button_highlight={current_subpage && page.path === current_subpage.path}
							onclick={e => {e.preventDefault(); navigate(page)}}>
							<i class="icon i_{page.icon}"></i>
							<span>{page.title}</span>
						</a>
					{/if}
				{/each}
			</div>

			{#if current_subpage}
				<current_subpage.component />
			{/if}
		{:else}
			<current_page.component />
		{/if}
	</div>
{/if}

{#if current_page !== null && current_page.hide_frame !== true}
	<Footer/>
{/if}

<style>
.submenu {
	border-bottom: 2px solid var(--separator);
}
.tab_bar > .button {
	flex-direction: column;
	gap: 0;
}
</style>
