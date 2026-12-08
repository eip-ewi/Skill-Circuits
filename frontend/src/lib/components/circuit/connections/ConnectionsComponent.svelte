<script lang="ts">
    import ConnectionComponent from "./ConnectionComponent.svelte";
    import { onMount, tick } from "svelte";
    import { getGraph } from "../../../logic/circuit/circuit.svelte";
    import { areColumnsEnabled } from "../../../dto/columns.svelte";

    let visible: boolean = $state(false);

    onMount(async () => {
        await tick();
        visible = true;
    });
</script>

<svg data-interactible={!areColumnsEnabled()}>
    {#if visible}
        {#each getGraph().getEdges() as edge (`${edge.from.id}:${edge.to.id}`)}
            <ConnectionComponent from={edge.from} to={edge.to}></ConnectionComponent>
        {/each}
    {/if}
</svg>

<style>
    svg {
        filter: drop-shadow(
            0.75rem 1.25rem 1rem color-mix(in srgb, var(--shadow-colour) 20%, transparent)
        );
        height: 100%;
        position: absolute;
        overflow: visible;
        width: 100%;
        /* Must be >= 1 for lines to be interactable */
        z-index: var(--connection-layer);
    }

    svg[data-interactible="false"] {
        pointer-events: none;
    }
</style>
