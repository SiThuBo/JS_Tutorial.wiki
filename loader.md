# Loader

The `Loader` is global common function or object. It can be call every page except login.

## Start loading

```js
loader.start();
```

## Stop loading

```js
loader.stop();
```

## Customizing Loader

The file was place in `resources\views\components\loader.blade.php`. We used [tailwindcss](https://tailwindcss.com) for design.

**Code**

```html
<style>
    .loader {
        border-top-color: #1ab394;
        -webkit-animation: spinner 1.5s linear infinite;
        animation: spinner 1.5s linear infinite;
    }

    @-webkit-keyframes spinner {
        0% {
            -webkit-transform: rotate(0deg);
        }

        100% {
            -webkit-transform: rotate(360deg);
        }
    }

    @keyframes spinner {
        0% {
            transform: rotate(0deg);
        }

        100% {
            transform: rotate(360deg);
        }
    }
</style>

<div id="loader" style="z-index: 3000"
    class="tw-bg-gray-700 tw-fixed tw-flex tw-flex-col tw-h-screen tw-items-center tw-justify-center tw-opacity-75 tw-w-full">
    <div
        class="loader tw-ease-linear tw-rounded-full tw-border-4 tw-border-t-4 tw-border-gray-200 tw-h-8 tw-w-8 tw-mb-4">
    </div>
    <h2 class="tw-text-center tw-text-white tw-text-xl tw-font-semibold">Loading...</h2>
</div>

<script>
class Loader {
  constructor(options) {
    this.defaultOptions = { el: "#loader", delay: 500, hideClass: "tw-hidden" };
    this.options = { ...this.defaultOptions, ...options };
  }

  start() {
    document.querySelector(this.options.el).classList.remove(this.options.hideClass);
  }

  stop() {
    setTimeout(() => {
        document.querySelector(this.options.el).classList.add(this.options.hideClass);
    }, this.options.delay);
  }
}

window.loader = new Loader();

window.addEventListener("load", () => {
  loader.stop();
});
</script>
```