<script>
    let { index, children, ...rest } = $props();

</script>

<div {...rest} class={'h-screen w-full flex flex-col ' + rest.class}>
    {@render children()}
</div>