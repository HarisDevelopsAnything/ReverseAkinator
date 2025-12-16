<script lang="ts">
    
</script>

<main>
    <div>
        <h2>Welcome to Reverse Akinator!</h2>
        <p>Here, you can play a fun game where you try to guess the character the system is thinking of by asking a series of questions.</p>
        <p>Select the category of what you will be guessing.</p>
        <div class="btn-group" role="group" aria-label="Category selection">
            <button type="button" class="btn btn-secondary" onclick={()=>category=0}>Characters</button>
            <button type="button" class="btn btn-secondary">Animals</button>
            <button type="button" class="btn btn-secondary">Objects</button>
        </div>
    </div>
</main>