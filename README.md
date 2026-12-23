[兒童每日飲食指南配對遊戲.html](https://github.com/user-attachments/files/36767036/default.html)
<!DOCTYPE html>
<html lang="zh-TW"><head><script data-bard-client-injected="true">
  document.addEventListener('input', (event) => {
    if (event.target && (event.target.isContentEditable || event.target.hasAttribute('contenteditable'))) {
      const clonedDoc = document.cloneNode(true);
      const injectedScripts = clonedDoc.querySelectorAll('[data-bard-client-injected="true"]');
      injectedScripts.forEach(el => el.remove());
      window.parent.postMessage({
        type: 'inlineEdit',
        html: '<!DOCTYPE html>\n' + clonedDoc.documentElement.outerHTML
      }, '*');
    }
  });
</script><script data-bard-client-injected="true">(function(){'use strict';window.addEventListener("message",a=>{a.data&&a.data.type==="SUPPLEMENTAL_DATA_UPDATE"&&window.dispatchEvent(new CustomEvent("supplementaldataupdate",{detail:a.data.data}))});}).call(this);
</script><script data-bard-client-injected="true">(function() {
  const SCROLL_KEYS = new Set([
    'ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight',
    ' ', 'Spacebar', 'PageUp', 'PageDown', 'Home', 'End',
  ]);
  const HORIZONTAL_KEYS = new Set(['ArrowLeft', 'ArrowRight']);

  function isTextEntryTarget(target) {
    if (!target) return false;
    const tagName = target.tagName;
    return tagName === 'INPUT' || tagName === 'TEXTAREA' ||
        tagName === 'SELECT' || target.isContentEditable === true;
  }

  // An element absorbs the key only if it both overflows on the axis being
  // scrolled and is configured to scroll on that axis. The cheap dimension
  // test runs first because getComputedStyle forces a style recalc, and this
  // runs on every keypress. Each axis is read from its own longhand: the
  // 'overflow' shorthand serializes as two values when the axes differ, which
  // is the common 'overflow-x: hidden; overflow-y: auto' pane.
  function canScroll(node, horizontal) {
    const overflows = horizontal ? node.scrollWidth > node.clientWidth
                                 : node.scrollHeight > node.clientHeight;
    if (!overflows) return false;
    const style = window.getComputedStyle(node);
    const overflow = horizontal ? style.overflowX : style.overflowY;
    return overflow === 'auto' || overflow === 'scroll';
  }

  // Walks up from the event target so nested scrollers keep their behavior.
  // <body> is included because pages that pin the root height make it the
  // scroll container.
  function hasScrollableAncestor(target, horizontal) {
    let node = target;
    while (node && node !== document.documentElement) {
      if (canScroll(node, horizontal)) return true;
      node = node.parentElement;
    }
    return false;
  }

  function rootCanScroll(horizontal) {
    const scroller = document.scrollingElement || document.documentElement;
    if (!scroller) return false;
    // Tolerate a pixel of rounding so subpixel layouts do not look scrollable.
    return horizontal ? scroller.scrollWidth > window.innerWidth + 1
                      : scroller.scrollHeight > window.innerHeight + 1;
  }

  window.addEventListener('keydown', function(event) {
    if (!SCROLL_KEYS.has(event.key)) return;
    if (event.defaultPrevented) return;
    // Alt and Meta turn arrows into browser history navigation, and Ctrl is
    // reserved for shortcuts, so none of them are scroll intent.
    if (event.altKey || event.metaKey || event.ctrlKey) return;

    const target = event.target;
    if (isTextEntryTarget(target)) return;

    // Anything that can still absorb the scroll gets to keep it.
    const horizontal = HORIZONTAL_KEYS.has(event.key);
    if (rootCanScroll(horizontal)) return;
    if (hasScrollableAncestor(target, horizontal)) return;

    event.preventDefault();
  }, {capture: true, passive: false});
})();</script><script data-bard-client-injected="true">
let realOriginalGetUserMedia = null;
if (navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
  realOriginalGetUserMedia = navigator.mediaDevices.getUserMedia.bind(navigator.mediaDevices);
}

(function() {
  if (navigator.mediaDevices && navigator.mediaDevices.__proto__) {
    try {
      Object.defineProperty(navigator.mediaDevices.__proto__, 'getUserMedia', {
        get: function() {
          return undefined; // Or throw an error
        },
        configurable: false
      });
    } catch (error) {
      console.error("Error defining prototype getter:", error);
    }
  }
})();

(function() {
  const pendingMediaResolvers = {};
  let nextMediaPromiseId = 0;

  function requestMediaPermissions(constraints) {
    const mediaPromiseId = nextMediaPromiseId++;
    const promise = new Promise((resolve, reject) => {
      pendingMediaResolvers[mediaPromiseId] = (granted) => {
        delete pendingMediaResolvers[mediaPromiseId];
        resolve(granted);
      };
    });

    window.parent.postMessage({
      type: 'requestMediaPermission',
      constraints: constraints,
      promiseId: mediaPromiseId,
    }, '*');

    return promise;
  }

  let originalGetUserMedia = realOriginalGetUserMedia;

  function interceptGetUserMedia() {
    if (navigator.mediaDevices) {
      Object.defineProperty(navigator.mediaDevices, 'getUserMedia', {
        value: function(constraints) {
          return requestMediaPermissions(constraints).then((granted) => {
            if (granted) {
              if (originalGetUserMedia) {
                return originalGetUserMedia(constraints);
              } else {
                throw new Error("Original getUserMedia not available.");
              }
            } else {
              throw new DOMException('Permission denied', 'NotAllowedError');
            }
          });
        },
        writable: false,
        configurable: false
      });
    }
  }

  interceptGetUserMedia();

  const observer = new MutationObserver(function(mutationsList, observer) {
    for (const mutation of mutationsList) {
      if (mutation.type === 'reconfigured' && mutation.name === 'getUserMedia' && mutation.object === navigator.mediaDevices) {
        interceptGetUserMedia();
      } else if (mutation.type === 'attributes' && mutation.attributeName === 'getUserMedia' && mutation.target === navigator.mediaDevices) {
        interceptGetUserMedia();
      } else if (mutation.type === 'childList' && mutation.addedNodes) {
        mutation.addedNodes.forEach(node => {
          if (node === navigator.mediaDevices) {
            interceptGetUserMedia();
          }
        });
      }
    }
  });

  function interceptSpeechRecognition() {
    if (!window.SpeechRecognition && !window.webkitSpeechRecognition) {
      return;
    }

    const OriginalSpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;

    const SpeechRecognitionWrapper = function(...args) {
      const recognizer = new OriginalSpeechRecognition(...args);
      const originalStart = recognizer.start.bind(recognizer);

      recognizer.start = function() {
        requestMediaPermissions({ audio: true }).then(granted => {
          if (granted) {
            originalStart();
          } else {
            const errorEvent = new SpeechRecognitionErrorEvent('error');
            errorEvent.error = 'not-allowed'; // This is the standard error for permission denial.
            recognizer.dispatchEvent(errorEvent);
          }
        });
      };

      return recognizer;
    };

    SpeechRecognitionWrapper.prototype = OriginalSpeechRecognition.prototype;
    SpeechRecognitionWrapper.prototype.constructor = SpeechRecognitionWrapper;

    if (window.SpeechRecognition) {
      window.SpeechRecognition = SpeechRecognitionWrapper;
    }
    if (window.webkitSpeechRecognition) {
      window.webkitSpeechRecognition = SpeechRecognitionWrapper;
    }
  }

  interceptSpeechRecognition();

  window.addEventListener('message', function(event) {
    if (event.data) {
      if (event.data.type === 'resolveMediaPermission') {
        const { promiseId, granted } = event.data;
        if (pendingMediaResolvers[promiseId]) {
          pendingMediaResolvers[promiseId](granted);
        }
      }
    }
  });

})();</script><script ws-interception-config="{&quot;parentOrigin&quot;:&quot;https://gemini.google.com&quot;,&quot;proxiedDomains&quot;:[]}" data-bard-client-injected="true">(function(){'use strict';var u=typeof Object.defineProperties=="function"?Object.defineProperty:function(b,d,e){if(b==Array.prototype||b==Object.prototype)return b;b[d]=e.value;return b};function v(b){b=["object"==typeof globalThis&&globalThis,b,"object"==typeof window&&window,"object"==typeof self&&self,"object"==typeof global&&global];for(var d=0;d<b.length;++d){var e=b[d];if(e&&e.Math==Math)return e}throw Error("Cannot find global object");}var w=v(this);
function y(b,d){if(d)a:{var e=w;b=b.split(".");for(var h=0;h<b.length-1;h++){var k=b[h];if(!(k in e))break a;e=e[k]}b=b[b.length-1];h=e[b];d=d(h);d!=h&&d!=null&&u(e,b,{configurable:!0,writable:!0,value:d})}}function z(b){function d(h){return b.next(h)}function e(h){return b.throw(h)}return new Promise(function(h,k){function m(n){n.done?h(n.value):Promise.resolve(n.value).then(d,e).then(m,k)}m(b.next())})}y("globalThis",function(b){return b||w});/*

 Copyright The Closure Library Authors.
 SPDX-License-Identifier: Apache-2.0
*/
function A(b,d){function e(){}e.prototype=d.prototype;b.i=d.prototype;b.prototype=new e;b.prototype.constructor=b;b.h=function(h,k,m){for(var n=Array(arguments.length-2),p=2;p<arguments.length;p++)n[p-2]=arguments[p];return d.prototype[k].apply(h,n)}};function B(b,d,e="*"){function h(a){if(typeof a==="string")return F.encode(a).buffer;if(a instanceof ArrayBuffer)return a.slice(0);if(ArrayBuffer.isView(a))return a.buffer.slice(a.byteOffset,a.byteOffset+a.byteLength);throw Error("Invalid data type");}function k(a){a=h(a);var f={type:"send",data:new Uint8Array(a)},g;(g=r)==null||g.postMessage(f,[a])}function m(){if(!r)throw Error("Data port not captured yet.");r.onmessage=a=>{if(a.data.type==="message"){a=new MessageEvent("message",{data:G.decode(a.data.data)});
let f;(f=c.onmessage)==null||f.call(c,a);c.dispatchEvent(a)}}}function n(){if(!t)throw Error("Control port not captured yet.");t.onmessage=a=>{switch(a.data.type){case "open":l=1;var f=new Event("open"),g;(g=c.onopen)==null||g.call(c,f);c.dispatchEvent(f);q.forEach(H=>{k(H)});q=[];break;case "close":g=a.data;l=3;g=new CloseEvent("close",{code:g.code,reason:g.reason,wasClean:g.wasClean});(f=c.onclose)==null||f.call(c,g);c.dispatchEvent(g);break;case "error":l=3;f=new Event("error");let x;(x=c.onerror)==
null||x.call(c,f);c.dispatchEvent(f)}}}function p(a){return z(function*(){var f=new MessageChannel;t=f.port1;var g=new MessageChannel;r=g.port1;n();m();window.parent.postMessage({type:"websocket_open",portOrdering:["control","data"],url:b,protocols:a||[],connectionId:I},e,[f.port2,g.port2])}())}var c=Reflect.construct(EventTarget,[],new.target);c.CONNECTING=0;c.OPEN=1;c.CLOSING=2;c.CLOSED=3;c.url=b;c.binaryType="arraybuffer";c.protocol="";c.extensions="";var l=0,t=null,r=null,q=[],F=new TextEncoder,
G=new TextDecoder;c.onopen=null;c.onmessage=null;c.onclose=null;c.onerror=null;Object.defineProperty(c,"readyState",{get:()=>l,enumerable:!0,configurable:!0});Object.defineProperty(c,"bufferedAmount",{get:()=>{var a=0;q.forEach(f=>{a+=typeof f==="string"?f.length:f.byteLength});return a},enumerable:!0,configurable:!0});var I=function(){var a;return((a=globalThis.crypto)==null?0:a.randomUUID)?globalThis.crypto.randomUUID():"xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx".replace(/[xy]/g,f=>{var g=Math.random()*
16|0;return(f==="x"?g:g&3|8).toString(16)})}();c.send=a=>{if(l===1)a instanceof Blob?a.arrayBuffer().then(f=>{k(f)}):k(a);else if(l===0)if(typeof a==="string")q.push(a);else if(a instanceof ArrayBuffer||ArrayBuffer.isView(a))q.push(h(a));else throw Error("Sending Blob is not supported before the connection is open.");else console.debug("WebSocket send called in CLOSING or CLOSED state; ignored.")};c.close=(a=1E3,f="")=>{if(l!==2&&l!==3){l=2;a={type:"close",code:a,reason:f,wasClean:a===1E3};var g;
(g=t)==null||g.postMessage(a)}};Promise.resolve().then(()=>p(d));return c}A(B,EventTarget);var C=document.currentScript,D=C==null?void 0:C.getAttribute("ws-interception-config");if(!D)throw Error("WebSocket Interceptor: Missing ws-interception-config attribute in the script tag.");var E=JSON.parse(D);if(!E.parentOrigin||typeof E.parentOrigin!=="string")throw Error("WebSocket Interceptor: Invalid parentOrigin in ws-interception-config");
(function(b){var d=Object.getOwnPropertyDescriptor(window,"WebSocket");if(!d||d.writable||d.configurable)d=Object.assign(function(e,h){try{let k=(new URL(e)).hostname;if(b.proxiedDomains.some(m=>k===m||k.endsWith(`.${m}`)))return new B(e,h,b.parentOrigin)}catch(k){throw window.parent.postMessage({type:"websocket_blocked",url:e,reason:"blocked_invalid_url"},b.parentOrigin),new DOMException(`WebSocket connection to '${e}' is not allowed in Canvas.`,"SecurityError");}window.parent.postMessage({type:"websocket_blocked",
url:e,reason:"blocked_domain_not_allowlisted"},b.parentOrigin);throw new DOMException(`WebSocket connection to '${e}' is not allowed in Canvas.`,"SecurityError");},{CONNECTING:0,OPEN:1,CLOSING:2,CLOSED:3}),Object.defineProperty(window,"WebSocket",{value:d,writable:!1,configurable:!1})})({proxiedDomains:E.proxiedDomains||[],parentOrigin:E.parentOrigin});}).call(this);
</script><script data-bard-client-injected="true">((function(modelInformation) {
  const originalFetch = window.fetch;
  // TODO: b/421908508 - Move these out of the script and match all generative AI model calls.
  let googleLlmBaseApiUrls = [
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.textModelName + ':streamGenerateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.textModelName + ':generateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageModelName + ':predict',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageModelName + ':predictLongRunning',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageEditModelName + ':generateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageTransformModelName + ':generateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.videoModelName + ':predict',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.videoModelName + ':predictLongRunning',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.ttsModelName + ':generateContent',
  ];
  modelInformation.deprecatedTextModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
    );
  });
  modelInformation.deprecatedImageModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':predict',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':predictLongRunning',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
    );
  });
  modelInformation.deprecatedGenerateImageModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
    );
  });
  modelInformation.deprecatedImageTransformModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
    );
  });

  const pendingFetchResolvers = {};
  let nextPromiseId = 0;

  function handleStringInput(input, optionsArgument) {
    const actualUrl = input;
    const fetchCallArgs = [actualUrl, optionsArgument];
    const effectiveOptions = optionsArgument || {};
    const bodyForApiKeyCheck = effectiveOptions.body;
    const bodyForPostMessage = effectiveOptions.body;
    return { actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage };
  }

  function handleRequestInput(input, optionsArgument) {
    const actualUrl = input.url;
    const fetchCallArgs = [input, optionsArgument];
    const effectiveOptions = { method: input.method, headers: new Headers(input.headers) };
    let bodyForApiKeyCheck;
    let bodyForPostMessage;

    if (optionsArgument) {
      if (optionsArgument.method) effectiveOptions.method = optionsArgument.method;
      if (optionsArgument.headers) effectiveOptions.headers = new Headers(optionsArgument.headers);
      if ('body' in optionsArgument) {
        bodyForApiKeyCheck = optionsArgument.body;
        bodyForPostMessage = optionsArgument.body;
      } else {
        bodyForApiKeyCheck = undefined;
        bodyForPostMessage = input.body;
      }
    } else {
      bodyForApiKeyCheck = undefined;
      bodyForPostMessage = input.body;
    }
    return { actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage };
  }

  window.fetch = function(input, optionsArgument) {
    let actualUrl;
    let fetchCallArgs;
    let effectiveOptions = {};
    let bodyForApiKeyCheck;
    let bodyForPostMessage;

    if (typeof input === 'string') {
      ({actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage} = handleStringInput(input, optionsArgument));
    } else if (input instanceof Request) {
      ({actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage} = handleRequestInput(input, optionsArgument));
    } else {
      return originalFetch.apply(window, [input, optionsArgument]);
    }

    effectiveOptions.method = effectiveOptions.method || 'GET';
    if (!effectiveOptions.headers) {
      effectiveOptions.headers = new Headers();
    }


    if (typeof actualUrl === 'string' && googleLlmBaseApiUrls.some((url) => actualUrl.startsWith(url))) {
      let apiKeyIsNull = true;

      const regex = new RegExp("models/([^:]+)");
      const modelNameMatch = actualUrl.match(regex);
      const modelName = modelNameMatch ? modelNameMatch[1] : 'unspecified';


      try {
        const urlObject = new URL(actualUrl);  // Use URL object for robust parsing
        const apiKeyParam = urlObject.searchParams.get('key');
        if (apiKeyParam) {
          apiKeyIsNull = false;
        }
      } catch (e) {
        // Continue checks even if URL parsing fails
      }

      if (apiKeyIsNull && effectiveOptions.headers) {
        const h = new Headers(effectiveOptions.headers);
        const apiKeyHeaderValue = h.get('X-API-Key') || h.get('x-api-key');
        if (apiKeyHeaderValue) {
          apiKeyIsNull = false;
          return originalFetch.apply(window, fetchCallArgs);
        }
      }

      if (apiKeyIsNull && effectiveOptions.method && ['POST', 'PUT', 'PATCH'].includes(effectiveOptions.method.toUpperCase()) && typeof bodyForApiKeyCheck === 'string') {
        try {
          const bodyData = JSON.parse(bodyForApiKeyCheck);
          if (bodyData && bodyData.apiKey) {
            apiKeyIsNull = false;
            return originalFetch.apply(window, fetchCallArgs);
          }
        } catch (e) {
          // Ignore JSON parsing errors
        }
      }

      if(apiKeyIsNull) {
        const promiseId = nextPromiseId++;
        const promise = new Promise((resolve) => {
          pendingFetchResolvers[promiseId] = (resolvedResponse) => {
            delete pendingFetchResolvers[promiseId];
            resolve(resolvedResponse);
          };
        });

        let serializedBodyForPostMessage;
        if (typeof bodyForPostMessage === 'string' || bodyForPostMessage == null) {
            serializedBodyForPostMessage = bodyForPostMessage;
        } else if (bodyForPostMessage instanceof ReadableStream) {
            serializedBodyForPostMessage = null;
        } else {
            try {
                serializedBodyForPostMessage = JSON.stringify(bodyForPostMessage);
            } catch (e) {
                serializedBodyForPostMessage = null;
            }
        }

        const messageOptions = {
            method: effectiveOptions.method,
            headers: Object.fromEntries(new Headers(effectiveOptions.headers).entries()),
            body: serializedBodyForPostMessage
        };

        window.parent.postMessage({
          type: 'requestFetch',
          url: actualUrl,
          modelName: modelName,
          options: messageOptions,
          promiseId: promiseId,
        }, '*');

        return promise;
      }
      return originalFetch.apply(window, fetchCallArgs);
    }
    return originalFetch.apply(window, fetchCallArgs);
  };

  window.addEventListener('message', function(event) {
    if (event.data && event.data.type === 'resolveFetch') {
      const { promiseId, response } = event.data;
      if (pendingFetchResolvers[promiseId]) {
        try {
          const reconstructedResponse = new Response(response.body, {
            status: response.status,
            statusText: response.statusText,
            headers: new Headers(response.headers),
          });
          pendingFetchResolvers[promiseId](reconstructedResponse);
        } catch (error) {
          pendingFetchResolvers[promiseId](new Response(null, { status: 500, statusText: "Interceptor Response Reconstruction Error" }));
        }
      }
    }
  });

}))({"textModelName":"gemini-3.5-flash-lite","imageModelName":"imagen-4.0-generate-001","imageEditModelName":"gemini-3.1-flash-image","imageTransformModelName":"gemini-3-pro-image","videoModelName":"veo-2.0-generate-001","ttsModelName":"gemini-2.5-flash-preview-tts","deprecatedTextModelNames":["gemini-2.0-flash","gemini-2.5-flash","gemini-2.5-flash-preview-04-17","gemini-2.5-flash-preview-05-20","gemini-2.5-flash-preview-09-2025","gemini-3-flash-preview","gemini-3.8-flash"],"deprecatedImageModelNames":["imagen-3.0-generate-001","imagen-3.0-generate-002"],"deprecatedGenerateImageModelNames":["gemini-2.5-flash-image-preview","gemini-2.5-flash-image","gemini-3.1-flash-image-preview"],"deprecatedImageTransformModelNames":["gemini-3-pro-image-preview-11-2025"]})</script><script data-bard-client-injected="true">(function() {
  const OVERLAY_SELECTOR =
    'dialog[open], [role="dialog"], [role="alertdialog"], [role="menu"], [role="listbox"], [role="combobox"]';

  function isVisibleOverlay(element) {
    if (element.closest('[hidden], [aria-hidden="true"], [inert]')) {
      return false;
    }
    if (window.getComputedStyle(element).visibility === 'hidden') {
      return false;
    }
    for (let cur = element; cur; cur = cur.parentElement) {
      if (window.getComputedStyle(cur).display === 'none') {
        return false;
      }
    }
    return true;
  }

  function hasOpenOverlay() {
    const candidates = document.querySelectorAll(OVERLAY_SELECTOR);
    for (let i = 0; i < candidates.length; i++) {
      if (isVisibleOverlay(candidates[i])) {
        return true;
      }
    }
    try {
      if (document.querySelector('[popover]:popover-open')) {
        return true;
      }
    } catch (e) {
      // Ignore engines that do not support :popover-open.
    }
    return false;
  }

  function isNonEmptySearchInput(target) {
    return (
      Boolean(target) &&
      target.tagName === 'INPUT' &&
      typeof target.type === 'string' &&
      target.type.toLowerCase() === 'search' &&
      typeof target.value === 'string' &&
      target.value.length > 0
    );
  }

  function shouldIgnoreEscape(event) {
    return (
      event.key !== 'Escape' ||
      event.altKey ||
      event.ctrlKey ||
      event.metaKey ||
      event.shiftKey ||
      event.isComposing ||
      event.repeat ||
      event.keyCode === 229 ||
      isNonEmptySearchInput(event.target)
    );
  }

  let shouldIgnoreCaptureState = false;

  window.addEventListener(
    'keydown',
    function(event) {
      if (event.key === 'Escape') {
        shouldIgnoreCaptureState =
          hasOpenOverlay() || isNonEmptySearchInput(event.target);
      }
    },
    {capture: true},
  );

  window.addEventListener('keydown', function(event) {
    if (
      shouldIgnoreEscape(event) ||
      event.defaultPrevented ||
      shouldIgnoreCaptureState
    ) {
      return;
    }
    const wasBlockedOnCapture = shouldIgnoreCaptureState;
    queueMicrotask(function() {
      if (event.defaultPrevented || wasBlockedOnCapture) {
        return;
      }
      if (window.parent && window.parent !== window) {
        window.parent.postMessage({'type': 'escapeKey'}, '*');
      }
    });
  });
})();</script><script data-bard-client-injected="true">(function() {
  function normalizeSlug(str) {
    try {
      return str
        .trim()
        .toLowerCase()
        .replace(/[^p{L}p{N}s_-]/gu, '')
        .replace(/s+/g, '-');
    } catch (e) {
      return str
        .trim()
        .toLowerCase()
        .replace(/[^a-z0-9s_-]/g, '')
        .replace(/s+/g, '-');
    }
  }

  function findTargetElement(hash) {
    if (!hash || hash === '#') {
      return null;
    }
    const rawId = hash.startsWith('#') ? hash.slice(1) : hash;
    let decodedId = rawId;
    try {
      decodedId = decodeURIComponent(rawId);
    } catch (e) {
      // Ignore URI malformed errors.
    }

    // 1. Direct ID match (raw and decoded).
    let target = document.getElementById(rawId) || document.getElementById(decodedId);
    if (target) {
      return target;
    }

    // 2. Name attribute match (<a name="...">).
    try {
      if (typeof CSS !== 'undefined' && CSS.escape) {
        target =
          document.querySelector('[name="' + CSS.escape(rawId) + '"]') ||
          document.querySelector('[name="' + CSS.escape(decodedId) + '"]');
      } else {
        const namedElements = document.getElementsByName(rawId);
        if (namedElements && namedElements.length > 0) {
          return namedElements[0];
        }
      }
    } catch (e) {
      // Ignore querySelector syntax errors.
    }
    if (target) {
      return target;
    }

    // 3. Match heading text by slug (for Markdown TOCs where headings lack explicit IDs).
    const targetSlug = normalizeSlug(decodedId);
    if (targetSlug) {
      for (const heading of document.querySelectorAll('h1, h2, h3, h4, h5, h6')) {
        if (normalizeSlug(heading.textContent || '') === targetSlug) {
          return heading;
        }
      }
    }

    return null;
  }

  document.addEventListener('click', function(event) {
    const target = event.target;
    const anchor = target && typeof target.closest === 'function' ? target.closest('a') : null;
    if (!anchor) {
      return;
    }

    const href = anchor.getAttribute('href');
    if (
      !href ||
      href.trim().toLowerCase().startsWith('javascript:') ||
      anchor.hasAttribute('download')
    ) {
      return;
    }

    // Check if the link is an in-page hash / anchor link.
    if (href.startsWith('#')) {
      event.preventDefault();
      const targetElement = findTargetElement(href);
      if (targetElement) {
        targetElement.scrollIntoView({behavior: 'smooth', block: 'start'});
      }
      return;
    }

    // Check if the URL has the same origin/pathname but with a hash.
    try {
      const url = new URL(anchor.href, window.location.href);
      if (
        url.hash &&
        url.origin === window.location.origin &&
        url.pathname === window.location.pathname
      ) {
        event.preventDefault();
        const targetElement = findTargetElement(url.hash);
        if (targetElement) {
          targetElement.scrollIntoView({behavior: 'smooth', block: 'start'});
        }
        return;
      }
    } catch (e) {
      // Fall through if URL parsing fails.
    }

    // For all external or full navigation links, prevent iframe-level navigation
    // (which breaks in AGSA WebView or sandboxed iframes) and ensure they open
    // safely in a new tab/window.
    if (anchor.target !== '_blank') {
      event.preventDefault();
      window.open(anchor.href, '_blank', 'noopener,noreferrer');
    }
  }, {capture: true});
})();</script><script data-bard-client-injected="true">(function(){'use strict';function a(){window.parent.postMessage({type:"interaction"},"*")}window.addEventListener("click",a,{capture:!0,passive:!0});window.addEventListener("touchstart",a,{capture:!0,passive:!0});window.addEventListener("keydown",a,{capture:!0,passive:!0});}).call(this);
</script><script data-bard-client-injected="true">(function() {
  const originalConsoleLog = console.log;
  const originalConsoleError = console.error;

    /**
   * Normalizes an error event or a promise rejection reason into a structured error object.
   * @param {*} errorEventOrReason The error object or reason.
   * @return {object} Structured error data { message, name, stack }.
   */
  function getErrorObject(errorEventOrReason) {
    if (errorEventOrReason instanceof Error) {
      return {
        message: errorEventOrReason.message,
        name: errorEventOrReason.name,
        stack: errorEventOrReason.stack,
      };
    }
    // Fallback for non-Error objects.
    try {
      return {
        message: JSON.stringify(errorEventOrReason),
        name: 'UnknownErrorType',
        stack: null,
      };
    } catch (e) {
      return {
        message: String(errorEventOrReason),
        name: 'UnknownErrorTypeNonStringifiable',
        stack: null,
      };
    }
  }

  /**
   * Converts an array of arguments (from log/error) into a single string.
   * Handles Error objects specially to include their message and stack.
   * @param {Array<*>} args - Arguments passed to console methods.
   * @return {string} A string representation of the arguments.
   */
  function stringifyArgs(args) {
    return args
      .map((arg) => {
        if (arg instanceof Error) {
          const {message, stack} = arg;
          return `Error: ${message}${stack ? ('\nStack: ' + stack) : ''}`;
        }
        if (typeof arg === 'object' && arg !== null) {
          try {
            return JSON.stringify(arg);
          } catch (error) {
            return '[Circular Object]';
          }
        } else {
          return String(arg);
        }
      })
      .join(' ');
  }

  console.log = function(...args) {
    const logString = stringifyArgs(args);
    window.parent.postMessage({ type: 'log', message: logString }, '*');
    originalConsoleLog.apply(console, args);
  };

  console.error = function(...args) {
    let errorData;
    if (args.length > 0 && args[0] instanceof Error) {
      const err = args[0];
      // If the first arg is an Error, capture its details.
      errorData = {
        type: 'error',
        source: 'CONSOLE_ERROR',
        ...getErrorObject(err),
        rawArgsString: stringifyArgs(args.slice(1)),
        timestamp: new Date().toISOString(),
      };
    } else {
      // If not an Error object, treat all args as a general error message.
      errorData = {
        type: 'error',
        source: 'CONSOLE_ERROR',
        message: stringifyArgs(args),
        name: 'ConsoleLoggedError',
        stack: null,
        timestamp: new Date().toISOString(),
      };
    }
    window.parent.postMessage(errorData, '*');
    originalConsoleError.apply(console, args);
  };

  // Listen for global unhandled synchronous errors.
  window.addEventListener('error', function(event) {
    const errorDetails = event.error ? getErrorObject(event.error) : {
      message: event.message,
      name: 'GlobalError',
      stack: null,
      filename: event.filename,
      lineno: event.lineno,
      colno: event.colno,
    };

    window.parent.postMessage({
      type: 'error',
      source: 'global',
      ...errorDetails,
      message: errorDetails.message || event.message,
      timestamp: new Date().toISOString(),
    }, '*');
  });

  // Listen for unhandled promise rejections (asynchronous errors).
  window.addEventListener('unhandledrejection', function(event) {
    const errorDetails = getErrorObject(event.reason);

    window.parent.postMessage({
      type: 'error',
      source: 'unhandledrejection',
      ...errorDetails,
      message: errorDetails.message || 'Unhandled Promise Rejection',
      timestamp: new Date().toISOString(),
    }, '*');
  });

})();</script>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>兒童每日飲食指南配對學習遊戲</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Canvas Confetti for game clear celebration -->
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.5.1/dist/confetti.browser.min.js" crossorigin="anonymous"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Fredoka:wght@400;600;700&family=Noto+Sans+TC:wght@400;600;800&display=swap');
        
        body {
            font-family: 'Noto Sans TC', 'Fredoka', sans-serif;
            background-color: #f0fdf4;
        }

        .card-shadow {
            box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.08), 0 8px 10px -6px rgba(0, 0, 0, 0.05);
        }

        .bounce-hover:hover {
            transform: translateY(-4px);
            transition: all 0.2s ease;
        }

        .matched-card {
            background-color: #dcfce7 !important;
            border-color: #22c55e !important;
            opacity: 0.7;
            pointer-events: none;
        }

        .selected-card {
            border-color: #3b82f6 !important;
            background-color: #eff6ff !important;
            transform: scale(1.02);
        }
    </style>
<style>*, ::before, ::after{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }::backdrop{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }/* ! tailwindcss v3.4.17 | MIT License | https://tailwindcss.com */*,::after,::before{box-sizing:border-box;border-width:0;border-style:solid;border-color:#e5e7eb}::after,::before{--tw-content:''}:host,html{line-height:1.5;-webkit-text-size-adjust:100%;-moz-tab-size:4;tab-size:4;font-family:ui-sans-serif, system-ui, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji";font-feature-settings:normal;font-variation-settings:normal;-webkit-tap-highlight-color:transparent}body{margin:0;line-height:inherit}hr{height:0;color:inherit;border-top-width:1px}abbr:where([title]){-webkit-text-decoration:underline dotted;text-decoration:underline dotted}h1,h2,h3,h4,h5,h6{font-size:inherit;font-weight:inherit}a{color:inherit;text-decoration:inherit}b,strong{font-weight:bolder}code,kbd,pre,samp{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;font-feature-settings:normal;font-variation-settings:normal;font-size:1em}small{font-size:80%}sub,sup{font-size:75%;line-height:0;position:relative;vertical-align:baseline}sub{bottom:-.25em}sup{top:-.5em}table{text-indent:0;border-color:inherit;border-collapse:collapse}button,input,optgroup,select,textarea{font-family:inherit;font-feature-settings:inherit;font-variation-settings:inherit;font-size:100%;font-weight:inherit;line-height:inherit;letter-spacing:inherit;color:inherit;margin:0;padding:0}button,select{text-transform:none}button,input:where([type=button]),input:where([type=reset]),input:where([type=submit]){-webkit-appearance:button;background-color:transparent;background-image:none}:-moz-focusring{outline:auto}:-moz-ui-invalid{box-shadow:none}progress{vertical-align:baseline}::-webkit-inner-spin-button,::-webkit-outer-spin-button{height:auto}[type=search]{-webkit-appearance:textfield;outline-offset:-2px}::-webkit-search-decoration{-webkit-appearance:none}::-webkit-file-upload-button{-webkit-appearance:button;font:inherit}summary{display:list-item}blockquote,dd,dl,figure,h1,h2,h3,h4,h5,h6,hr,p,pre{margin:0}fieldset{margin:0;padding:0}legend{padding:0}menu,ol,ul{list-style:none;margin:0;padding:0}dialog{padding:0}textarea{resize:vertical}input::placeholder,textarea::placeholder{opacity:1;color:#9ca3af}[role=button],button{cursor:pointer}:disabled{cursor:default}audio,canvas,embed,iframe,img,object,svg,video{display:block;vertical-align:middle}img,video{max-width:100%;height:auto}[hidden]:where(:not([hidden=until-found])){display:none}.sticky{position:sticky}.top-0{top:0px}.z-50{z-index:50}.mx-auto{margin-left:auto;margin-right:auto}.mb-4{margin-bottom:1rem}.mr-1{margin-right:0.25rem}.mt-4{margin-top:1rem}.mb-2{margin-bottom:0.5rem}.flex{display:flex}.grid{display:grid}.hidden{display:none}.min-h-\[200px\]{min-height:200px}.min-h-screen{min-height:100vh}.w-full{width:100%}.min-w-\[180px\]{min-width:180px}.max-w-5xl{max-width:64rem}.flex-1{flex:1 1 0%}.flex-grow{flex-grow:1}.cursor-pointer{cursor:pointer}.grid-cols-1{grid-template-columns:repeat(1, minmax(0, 1fr))}.flex-col{flex-direction:column}.items-center{align-items:center}.justify-center{justify-content:center}.justify-between{justify-content:space-between}.justify-around{justify-content:space-around}.gap-1{gap:0.25rem}.gap-2{gap:0.5rem}.gap-3{gap:0.75rem}.gap-4{gap:1rem}.gap-6{gap:1.5rem}.gap-1\.5{gap:0.375rem}.space-x-2 > :not([hidden]) ~ :not([hidden]){--tw-space-x-reverse:0;margin-right:calc(0.5rem * var(--tw-space-x-reverse));margin-left:calc(0.5rem * calc(1 - var(--tw-space-x-reverse)))}.space-x-3 > :not([hidden]) ~ :not([hidden]){--tw-space-x-reverse:0;margin-right:calc(0.75rem * var(--tw-space-x-reverse));margin-left:calc(0.75rem * calc(1 - var(--tw-space-x-reverse)))}.space-y-1 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.25rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.25rem * var(--tw-space-y-reverse))}.space-y-3 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.75rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.75rem * var(--tw-space-y-reverse))}.space-y-4 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1rem * var(--tw-space-y-reverse))}.space-y-6 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1.5rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1.5rem * var(--tw-space-y-reverse))}.space-y-8 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(2rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(2rem * var(--tw-space-y-reverse))}.space-y-2 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.5rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.5rem * var(--tw-space-y-reverse))}.space-y-2\.5 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.625rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.625rem * var(--tw-space-y-reverse))}.whitespace-pre-line{white-space:pre-line}.rounded-2xl{border-radius:1rem}.rounded-3xl{border-radius:1.5rem}.rounded-full{border-radius:9999px}.rounded-lg{border-radius:0.5rem}.rounded-xl{border-radius:0.75rem}.rounded{border-radius:0.25rem}.rounded-r-xl{border-top-right-radius:0.75rem;border-bottom-right-radius:0.75rem}.rounded-t-xl{border-top-left-radius:0.75rem;border-top-right-radius:0.75rem}.border{border-width:1px}.border-2{border-width:2px}.border-b{border-bottom-width:1px}.border-b-4{border-bottom-width:4px}.border-l-4{border-left-width:4px}.border-t{border-top-width:1px}.border-dashed{border-style:dashed}.border-amber-100{--tw-border-opacity:1;border-color:rgb(254 243 199 / var(--tw-border-opacity, 1))}.border-amber-300{--tw-border-opacity:1;border-color:rgb(252 211 77 / var(--tw-border-opacity, 1))}.border-amber-400{--tw-border-opacity:1;border-color:rgb(251 191 36 / var(--tw-border-opacity, 1))}.border-emerald-100{--tw-border-opacity:1;border-color:rgb(209 250 229 / var(--tw-border-opacity, 1))}.border-emerald-300{--tw-border-opacity:1;border-color:rgb(110 231 183 / var(--tw-border-opacity, 1))}.border-emerald-600{--tw-border-opacity:1;border-color:rgb(5 150 105 / var(--tw-border-opacity, 1))}.border-purple-100{--tw-border-opacity:1;border-color:rgb(243 232 255 / var(--tw-border-opacity, 1))}.border-purple-200{--tw-border-opacity:1;border-color:rgb(233 213 255 / var(--tw-border-opacity, 1))}.border-slate-200{--tw-border-opacity:1;border-color:rgb(226 232 240 / var(--tw-border-opacity, 1))}.border-slate-700{--tw-border-opacity:1;border-color:rgb(51 65 85 / var(--tw-border-opacity, 1))}.border-transparent{border-color:transparent}.border-emerald-700\/80{border-color:rgb(4 120 87 / 0.8)}.bg-amber-100{--tw-bg-opacity:1;background-color:rgb(254 243 199 / var(--tw-bg-opacity, 1))}.bg-amber-50{--tw-bg-opacity:1;background-color:rgb(255 251 235 / var(--tw-bg-opacity, 1))}.bg-amber-500{--tw-bg-opacity:1;background-color:rgb(245 158 11 / var(--tw-bg-opacity, 1))}.bg-blue-100{--tw-bg-opacity:1;background-color:rgb(219 234 254 / var(--tw-bg-opacity, 1))}.bg-emerald-100{--tw-bg-opacity:1;background-color:rgb(209 250 229 / var(--tw-bg-opacity, 1))}.bg-emerald-50{--tw-bg-opacity:1;background-color:rgb(236 253 245 / var(--tw-bg-opacity, 1))}.bg-emerald-500{--tw-bg-opacity:1;background-color:rgb(16 185 129 / var(--tw-bg-opacity, 1))}.bg-emerald-600{--tw-bg-opacity:1;background-color:rgb(5 150 105 / var(--tw-bg-opacity, 1))}.bg-emerald-900{--tw-bg-opacity:1;background-color:rgb(6 78 59 / var(--tw-bg-opacity, 1))}.bg-purple-100{--tw-bg-opacity:1;background-color:rgb(243 232 255 / var(--tw-bg-opacity, 1))}.bg-purple-50{--tw-bg-opacity:1;background-color:rgb(250 245 255 / var(--tw-bg-opacity, 1))}.bg-purple-600{--tw-bg-opacity:1;background-color:rgb(147 51 234 / var(--tw-bg-opacity, 1))}.bg-slate-100{--tw-bg-opacity:1;background-color:rgb(241 245 249 / var(--tw-bg-opacity, 1))}.bg-slate-200{--tw-bg-opacity:1;background-color:rgb(226 232 240 / var(--tw-bg-opacity, 1))}.bg-slate-50{--tw-bg-opacity:1;background-color:rgb(248 250 252 / var(--tw-bg-opacity, 1))}.bg-slate-800{--tw-bg-opacity:1;background-color:rgb(30 41 59 / var(--tw-bg-opacity, 1))}.bg-white{--tw-bg-opacity:1;background-color:rgb(255 255 255 / var(--tw-bg-opacity, 1))}.bg-emerald-700{--tw-bg-opacity:1;background-color:rgb(4 120 87 / var(--tw-bg-opacity, 1))}.bg-emerald-800\/60{background-color:rgb(6 95 70 / 0.6)}.p-2{padding:0.5rem}.p-3{padding:0.75rem}.p-4{padding:1rem}.p-5{padding:1.25rem}.p-6{padding:1.5rem}.p-3\.5{padding:0.875rem}.px-3{padding-left:0.75rem;padding-right:0.75rem}.px-4{padding-left:1rem;padding-right:1rem}.px-6{padding-left:1.5rem;padding-right:1.5rem}.py-1{padding-top:0.25rem;padding-bottom:0.25rem}.py-1\.5{padding-top:0.375rem;padding-bottom:0.375rem}.py-2{padding-top:0.5rem;padding-bottom:0.5rem}.py-2\.5{padding-top:0.625rem;padding-bottom:0.625rem}.py-3{padding-top:0.75rem;padding-bottom:0.75rem}.py-4{padding-top:1rem;padding-bottom:1rem}.py-6{padding-top:1.5rem;padding-bottom:1.5rem}.px-2{padding-left:0.5rem;padding-right:0.5rem}.py-0\.5{padding-top:0.125rem;padding-bottom:0.125rem}.pb-3{padding-bottom:0.75rem}.pt-2{padding-top:0.5rem}.text-left{text-align:left}.text-center{text-align:center}.text-2xl{font-size:1.5rem;line-height:2rem}.text-3xl{font-size:1.875rem;line-height:2.25rem}.text-lg{font-size:1.125rem;line-height:1.75rem}.text-sm{font-size:0.875rem;line-height:1.25rem}.text-xl{font-size:1.25rem;line-height:1.75rem}.text-xs{font-size:0.75rem;line-height:1rem}.text-base{font-size:1rem;line-height:1.5rem}.font-bold{font-weight:700}.font-extrabold{font-weight:800}.font-semibold{font-weight:600}.font-medium{font-weight:500}.uppercase{text-transform:uppercase}.leading-relaxed{line-height:1.625}.leading-tight{line-height:1.25}.tracking-wider{letter-spacing:0.05em}.text-amber-400{--tw-text-opacity:1;color:rgb(251 191 36 / var(--tw-text-opacity, 1))}.text-amber-500{--tw-text-opacity:1;color:rgb(245 158 11 / var(--tw-text-opacity, 1))}.text-amber-900{--tw-text-opacity:1;color:rgb(120 53 15 / var(--tw-text-opacity, 1))}.text-blue-600{--tw-text-opacity:1;color:rgb(37 99 235 / var(--tw-text-opacity, 1))}.text-emerald-100{--tw-text-opacity:1;color:rgb(209 250 229 / var(--tw-text-opacity, 1))}.text-emerald-500{--tw-text-opacity:1;color:rgb(16 185 129 / var(--tw-text-opacity, 1))}.text-emerald-600{--tw-text-opacity:1;color:rgb(5 150 105 / var(--tw-text-opacity, 1))}.text-emerald-700{--tw-text-opacity:1;color:rgb(4 120 87 / var(--tw-text-opacity, 1))}.text-emerald-800{--tw-text-opacity:1;color:rgb(6 95 70 / var(--tw-text-opacity, 1))}.text-purple-500{--tw-text-opacity:1;color:rgb(168 85 247 / var(--tw-text-opacity, 1))}.text-slate-400{--tw-text-opacity:1;color:rgb(148 163 184 / var(--tw-text-opacity, 1))}.text-slate-500{--tw-text-opacity:1;color:rgb(100 116 139 / var(--tw-text-opacity, 1))}.text-slate-600{--tw-text-opacity:1;color:rgb(71 85 105 / var(--tw-text-opacity, 1))}.text-slate-700{--tw-text-opacity:1;color:rgb(51 65 85 / var(--tw-text-opacity, 1))}.text-slate-800{--tw-text-opacity:1;color:rgb(30 41 59 / var(--tw-text-opacity, 1))}.text-white{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.text-amber-300{--tw-text-opacity:1;color:rgb(252 211 77 / var(--tw-text-opacity, 1))}.text-blue-900{--tw-text-opacity:1;color:rgb(30 58 138 / var(--tw-text-opacity, 1))}.text-emerald-100\/90{color:rgb(209 250 229 / 0.9)}.text-slate-300{--tw-text-opacity:1;color:rgb(203 213 225 / var(--tw-text-opacity, 1))}.shadow{--tw-shadow:0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 1px 3px 0 var(--tw-shadow-color), 0 1px 2px -1px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-lg{--tw-shadow:0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 10px 15px -3px var(--tw-shadow-color), 0 4px 6px -4px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-xl{--tw-shadow:0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 20px 25px -5px var(--tw-shadow-color), 0 8px 10px -6px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.transition{transition-property:color, background-color, border-color, fill, stroke, opacity, box-shadow, transform, filter, -webkit-text-decoration-color, -webkit-backdrop-filter;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter, -webkit-text-decoration-color, -webkit-backdrop-filter;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.hover\:border-emerald-500:hover{--tw-border-opacity:1;border-color:rgb(16 185 129 / var(--tw-border-opacity, 1))}.hover\:bg-amber-400:hover{--tw-bg-opacity:1;background-color:rgb(251 191 36 / var(--tw-bg-opacity, 1))}.hover\:bg-amber-600:hover{--tw-bg-opacity:1;background-color:rgb(217 119 6 / var(--tw-bg-opacity, 1))}.hover\:bg-emerald-400:hover{--tw-bg-opacity:1;background-color:rgb(52 211 153 / var(--tw-bg-opacity, 1))}.hover\:bg-emerald-600:hover{--tw-bg-opacity:1;background-color:rgb(5 150 105 / var(--tw-bg-opacity, 1))}.hover\:bg-purple-700:hover{--tw-bg-opacity:1;background-color:rgb(126 34 206 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-300:hover{--tw-bg-opacity:1;background-color:rgb(203 213 225 / var(--tw-bg-opacity, 1))}.hover\:bg-emerald-50:hover{--tw-bg-opacity:1;background-color:rgb(236 253 245 / var(--tw-bg-opacity, 1))}.hover\:text-slate-700:hover{--tw-text-opacity:1;color:rgb(51 65 85 / var(--tw-text-opacity, 1))}.focus\:outline-none:focus{outline:2px solid transparent;outline-offset:2px}.focus\:ring-2:focus{--tw-ring-offset-shadow:var(--tw-ring-inset) 0 0 0 var(--tw-ring-offset-width) var(--tw-ring-offset-color);--tw-ring-shadow:var(--tw-ring-inset) 0 0 0 calc(2px + var(--tw-ring-offset-width)) var(--tw-ring-color);box-shadow:var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow, 0 0 #0000)}.focus\:ring-amber-400:focus{--tw-ring-opacity:1;--tw-ring-color:rgb(251 191 36 / var(--tw-ring-opacity, 1))}.focus\:ring-purple-400:focus{--tw-ring-opacity:1;--tw-ring-color:rgb(192 132 252 / var(--tw-ring-opacity, 1))}@media (min-width: 640px){.sm\:grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}}@media (min-width: 768px){.md\:w-auto{width:auto}.md\:grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.md\:grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}.md\:flex-row{flex-direction:row}.md\:flex-col{flex-direction:column}.md\:space-x-4 > :not([hidden]) ~ :not([hidden]){--tw-space-x-reverse:0;margin-right:calc(1rem * var(--tw-space-x-reverse));margin-left:calc(1rem * calc(1 - var(--tw-space-x-reverse)))}.md\:border-t{border-top-width:1px}.md\:p-6{padding:1.5rem}.md\:pt-0{padding-top:0px}.md\:text-2xl{font-size:1.5rem;line-height:2rem}.md\:text-sm{font-size:0.875rem;line-height:1.25rem}.md\:text-lg{font-size:1.125rem;line-height:1.75rem}}</style></head>
<body class="min-h-screen text-slate-800 flex flex-col justify-between">

    <header class="bg-emerald-600 text-white shadow-lg sticky top-0 z-50">
        <div class="max-w-5xl mx-auto px-4 py-3 flex justify-between items-center">
            <div class="flex items-center space-x-3">
                <span class="text-3xl">🥗</span>
                <div>
                    <h1 class="font-extrabold text-xl md:text-2xl leading-tight">兒童每日飲食指南配對王</h1>
                    <p class="text-xs text-emerald-100">適合 3～6 年級學童營養學習大挑戰</p>
                </div>
            </div>
            <div class="flex items-center gap-2">
                <button id="downloadHtmlBtn" onclick="downloadWebpage()" class="bg-amber-500 hover:bg-amber-400 text-white text-xs md:text-sm font-bold py-2 px-3 rounded-full flex items-center gap-1 border border-amber-300 transition shadow">
                    <i class="fa-solid fa-download"></i> 下載網頁
                </button>
                <button id="ttsInfoBtn" onclick="speakGuideSummary()" class="bg-emerald-500 hover:bg-emerald-400 text-white text-xs md:text-sm font-bold py-2 px-3 rounded-full flex items-center gap-1 border border-emerald-300 transition shadow">
                    <i class="fa-solid fa-volume-high"></i> 語音導覽
                </button>
            </div>
        </div>
    </header>

    <!-- MAIN CONTENT CONTAINER -->
    <main class="max-w-5xl mx-auto px-4 py-6 w-full flex-grow space-y-8">

        <section class="bg-white rounded-3xl p-5 md:p-6 card-shadow border-2 border-emerald-100">
            <div class="flex flex-col md:flex-row items-center gap-6">
                <div class="flex-grow space-y-3">
                    <span class="bg-emerald-100 text-emerald-800 text-xs font-bold px-3 py-1 rounded-full uppercase">國健署衛生福利部建議</span>
                    <h2 class="text-xl md:text-2xl font-bold text-slate-800">小學 3~6 年級學童每日飲食攝取量</h2>
                    <p class="text-slate-600 text-sm leading-relaxed">
                        根據衛生福利部國民健康署建議，均衡飲食可以提供足夠的熱量與營養素！請記憶下方各類別建議份量，準備挑戰配對遊戲吧！
                    </p>
                    
                    <!-- Quick Tips Box -->
                    <div class="bg-amber-50 border-l-4 border-amber-400 p-3 rounded-r-xl text-xs md:text-sm text-amber-900 space-y-1">
                        <div class="font-bold flex items-center gap-1">
                            <i class="fa-solid fa-lightbulb text-amber-500"></i> 口訣小叮嚀：
                        </div>
                        <p>每天早晚一杯奶、每餐水果拳頭大、飯和蔬菜一樣多、豆魚蛋肉一掌心、堅果種子一茶匙。</p>
                    </div>
                </div>
                
                <!-- Score & Stats Dashboard -->
                <div class="w-full md:w-auto flex md:flex-col justify-around gap-3 bg-slate-50 p-4 rounded-2xl border border-slate-200 text-center min-w-[180px]">
                    <div>
                        <div class="text-xs text-slate-500 font-semibold">遊戲得分</div>
                        <div id="scoreDisplay" class="text-3xl font-extrabold text-emerald-600">0</div>
                    </div>
                    <div class="border-t md:border-t border-slate-200 pt-2 md:pt-0">
                        <div class="text-xs text-slate-500 font-semibold">已配對成功</div>
                        <div id="matchedDisplay" class="text-2xl font-bold text-blue-600">0 / 6</div>
                    </div>
                </div>
            </div>
        </section>

        <div class="flex justify-center border-b border-slate-200 space-x-2 md:space-x-4">
            <button id="tabGameBtn" onclick="switchTab('game')" class="py-3 px-6 text-sm font-bold border-b-4 border-emerald-600 text-emerald-700 bg-white rounded-t-xl transition">
                <i class="fa-solid fa-puzzle-piece mr-1"></i> 1. 食物與份量配對
            </button>
            <button id="tabQuizBtn" onclick="switchTab('quiz')" class="py-3 px-6 text-sm font-bold border-b-4 border-transparent text-slate-500 hover:text-slate-700 bg-slate-100 rounded-t-xl transition">
                <i class="fa-solid fa-circle-question mr-1"></i> 2. 營養學堂測驗
            </button>
            <button id="tabAiBtn" onclick="switchTab('ai')" class="py-3 px-6 text-sm font-bold border-b-4 border-transparent text-slate-500 hover:text-slate-700 bg-slate-100 rounded-t-xl transition">
                <i class="fa-solid fa-wand-magic-sparkles mr-1 text-purple-500"></i> 3. AI 營養小幫手
            </button>
        </div>

        <section id="gameSection" class="space-y-6">
            <div class="flex justify-between items-center">
                <h3 class="text-lg font-bold text-slate-700 flex items-center gap-2">
                    <i class="fa-solid fa-hand-pointer text-emerald-500"></i> 請點擊「食物類別」後，再點擊「對應的建議攝取量」進行配對！
                </h3>
                <button onclick="resetGame()" class="text-xs bg-slate-200 hover:bg-slate-300 text-slate-700 font-bold py-1.5 px-3 rounded-lg transition">
                    <i class="fa-solid fa-arrows-rotate"></i> 重新開始
                </button>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <!-- Left Column: Food Categories -->
                <div class="space-y-3">
                    <h4 class="text-sm font-bold text-slate-500 uppercase tracking-wider text-center bg-emerald-100 py-1.5 rounded-lg">
                        食物類別
                    </h4>
                    <div id="categoryCards" class="grid grid-cols-1 gap-3"><div id="cat-veggies" class="p-4 rounded-2xl border-2 border-slate-200 bg-white cursor-pointer bounce-hover transition flex items-center justify-between card-shadow">
                    <div class="flex items-center space-x-3">
                        <span class="text-2xl">🥦</span>
                        <span class="font-bold text-slate-800">蔬菜類</span>
                    </div>
                    <i class="fa-regular fa-circle-check text-slate-300 text-xl status-icon"></i>
                </div><div id="cat-protein" class="p-4 rounded-2xl border-2 border-slate-200 bg-white cursor-pointer bounce-hover transition flex items-center justify-between card-shadow">
                    <div class="flex items-center space-x-3">
                        <span class="text-2xl">🍗</span>
                        <span class="font-bold text-slate-800">豆魚蛋肉類</span>
                    </div>
                    <i class="fa-regular fa-circle-check text-slate-300 text-xl status-icon"></i>
                </div><div id="cat-grains" class="p-4 rounded-2xl border-2 border-slate-200 bg-white cursor-pointer bounce-hover transition flex items-center justify-between card-shadow">
                    <div class="flex items-center space-x-3">
                        <span class="text-2xl">🍚</span>
                        <span class="font-bold text-slate-800">全穀雜糧類</span>
                    </div>
                    <i class="fa-regular fa-circle-check text-slate-300 text-xl status-icon"></i>
                </div><div id="cat-oils" class="p-4 rounded-2xl border-2 border-slate-200 bg-white cursor-pointer bounce-hover transition flex items-center justify-between card-shadow">
                    <div class="flex items-center space-x-3">
                        <span class="text-2xl">🥑</span>
                        <span class="font-bold text-slate-800">油脂與堅果種子類</span>
                    </div>
                    <i class="fa-regular fa-circle-check text-slate-300 text-xl status-icon"></i>
                </div><div id="cat-fruits" class="p-4 rounded-2xl border-2 border-slate-200 bg-white cursor-pointer bounce-hover transition flex items-center justify-between card-shadow">
                    <div class="flex items-center space-x-3">
                        <span class="text-2xl">🍎</span>
                        <span class="font-bold text-slate-800">水果類</span>
                    </div>
                    <i class="fa-regular fa-circle-check text-slate-300 text-xl status-icon"></i>
                </div><div id="cat-dairy" class="p-4 rounded-2xl border-2 border-slate-200 bg-white cursor-pointer bounce-hover transition flex items-center justify-between card-shadow">
                    <div class="flex items-center space-x-3">
                        <span class="text-2xl">🥛</span>
                        <span class="font-bold text-slate-800">乳品類</span>
                    </div>
                    <i class="fa-regular fa-circle-check text-slate-300 text-xl status-icon"></i>
                </div></div>
                </div>

                <!-- Right Column: Portions -->
                <div class="space-y-3">
                    <h4 class="text-sm font-bold text-slate-500 uppercase tracking-wider text-center bg-blue-100 py-1.5 rounded-lg">
                        一日建議攝取量
                    </h4>
                    <div id="portionCards" class="grid grid-cols-1 gap-3"><div id="por-dairy" class="p-4 rounded-2xl border-2 border-slate-200 bg-white cursor-pointer bounce-hover transition flex items-center justify-between card-shadow">
                    <div class="font-bold text-blue-900">1.5 杯（1杯240毫升）</div>
                    <i class="fa-regular fa-circle-check text-slate-300 text-xl status-icon"></i>
                </div><div id="por-protein" class="p-4 rounded-2xl border-2 border-slate-200 bg-white cursor-pointer bounce-hover transition flex items-center justify-between card-shadow">
                    <div class="font-bold text-blue-900">6 份</div>
                    <i class="fa-regular fa-circle-check text-slate-300 text-xl status-icon"></i>
                </div><div id="por-grains" class="p-4 rounded-2xl border-2 border-slate-200 bg-white cursor-pointer bounce-hover transition flex items-center justify-between card-shadow">
                    <div class="font-bold text-blue-900">3 ～ 4 碗</div>
                    <i class="fa-regular fa-circle-check text-slate-300 text-xl status-icon"></i>
                </div><div id="por-veggies" class="p-4 rounded-2xl border-2 border-slate-200 bg-white cursor-pointer bounce-hover transition flex items-center justify-between card-shadow">
                    <div class="font-bold text-blue-900">3 ～ 4 份</div>
                    <i class="fa-regular fa-circle-check text-slate-300 text-xl status-icon"></i>
                </div><div id="por-fruits" class="p-4 rounded-2xl border-2 border-slate-200 bg-white cursor-pointer bounce-hover transition flex items-center justify-between card-shadow">
                    <div class="font-bold text-blue-900">3 ～ 4 份</div>
                    <i class="fa-regular fa-circle-check text-slate-300 text-xl status-icon"></i>
                </div><div id="por-oils" class="p-4 rounded-2xl border-2 border-slate-200 bg-white cursor-pointer bounce-hover transition flex items-center justify-between card-shadow">
                    <div class="font-bold text-blue-900">油脂4～5茶匙 及 堅果種子類1份</div>
                    <i class="fa-regular fa-circle-check text-slate-300 text-xl status-icon"></i>
                </div></div>
                </div>
            </div>
        </section>

        <section id="quizSection" class="hidden space-y-6">
            <div class="bg-white rounded-3xl p-6 card-shadow border border-slate-200">
                <div class="flex justify-between items-center mb-4 border-b pb-3">
                    <h3 class="text-xl font-bold text-slate-800">飲食觀念大會考</h3>
                    <span id="quizProgress" class="text-xs font-bold text-emerald-600 bg-emerald-50 px-3 py-1 rounded-full">問題 1 / 4</span>
                </div>
                
                <div id="quizCard" class="space-y-4">
                <div class="text-base md:text-lg font-bold text-slate-800 mb-2">根據指南，3～6年級學童一日建議的「豆魚蛋肉類」攝取量是多少？</div>
                <div class="space-y-2.5">
                    <button onclick="checkAnswer(0)" class="w-full text-left p-3.5 rounded-xl border border-slate-200 hover:border-emerald-500 hover:bg-emerald-50 font-semibold text-slate-700 transition flex items-center justify-between">
                        <span>1. 3～4 份</span>
                        <i class="fa-regular fa-circle text-slate-300"></i>
                    </button>
                
                    <button onclick="checkAnswer(1)" class="w-full text-left p-3.5 rounded-xl border border-slate-200 hover:border-emerald-500 hover:bg-emerald-50 font-semibold text-slate-700 transition flex items-center justify-between">
                        <span>2. 6 份</span>
                        <i class="fa-regular fa-circle text-slate-300"></i>
                    </button>
                
                    <button onclick="checkAnswer(2)" class="w-full text-left p-3.5 rounded-xl border border-slate-200 hover:border-emerald-500 hover:bg-emerald-50 font-semibold text-slate-700 transition flex items-center justify-between">
                        <span>3. 1.5 杯</span>
                        <i class="fa-regular fa-circle text-slate-300"></i>
                    </button>
                
                    <button onclick="checkAnswer(3)" class="w-full text-left p-3.5 rounded-xl border border-slate-200 hover:border-emerald-500 hover:bg-emerald-50 font-semibold text-slate-700 transition flex items-center justify-between">
                        <span>4. 4～5 茶匙</span>
                        <i class="fa-regular fa-circle text-slate-300"></i>
                    </button>
                </div>
                <div id="quizFeedback" class="hidden mt-4 p-3.5 rounded-xl text-sm font-medium"></div>
            </div>
            </div>
        </section>

        <section id="aiSection" class="hidden space-y-6">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <!-- AI Diet Consultant -->
                <div class="bg-white rounded-3xl p-6 card-shadow border-2 border-purple-100 space-y-4">
                    <div class="flex items-center gap-3 border-b pb-3">
                        <span class="text-2xl p-2 bg-purple-100 rounded-2xl">🤖</span>
                        <div>
                            <h3 class="text-lg font-bold text-slate-800">AI 智慧營養師</h3>
                            <p class="text-xs text-slate-500">輸入今日三餐內容，讓 AI 幫你檢查有沒有營養均衡！</p>
                        </div>
                    </div>
                    
                    <div class="space-y-3">
                        <textarea id="userInputMeal" rows="3" class="w-full p-3 border border-slate-200 rounded-2xl focus:ring-2 focus:ring-purple-400 focus:outline-none text-sm" placeholder="範例：早上喝牛奶配吐司，中午吃雞腿便當跟炒高麗菜，晚上吃牛肉麵跟蘋果..."></textarea>
                        
                        <div class="flex gap-2">
                            <button onclick="analyzeDietWithGemini()" id="analyzeBtn" class="flex-1 bg-purple-600 hover:bg-purple-700 text-white font-bold py-2.5 px-4 rounded-xl transition text-sm flex items-center justify-center gap-2">
                                <i class="fa-solid fa-sparkles"></i> AI 營養健檢
                            </button>
                            <button onclick="speakAiAdvice()" id="speakAiBtn" class="hidden bg-emerald-500 hover:bg-emerald-600 text-white font-bold px-4 rounded-xl transition text-sm flex items-center justify-center gap-1">
                                <i class="fa-solid fa-volume-high"></i> 朗讀
                            </button>
                        </div>
                    </div>

                    <div id="aiAnalysisOutput" class="hidden p-4 bg-purple-50 rounded-2xl border border-purple-200 text-sm text-slate-700 leading-relaxed whitespace-pre-line">
                        <!-- AI Analysis output will go here -->
                    </div>
                </div>

                <!-- AI Meal Plate Generator -->
                <div class="bg-white rounded-3xl p-6 card-shadow border-2 border-amber-100 space-y-4 flex flex-col justify-between">
                    <div class="space-y-3">
                        <div class="flex items-center gap-3 border-b pb-3">
                            <span class="text-2xl p-2 bg-amber-100 rounded-2xl">🎨</span>
                            <div>
                                <h3 class="text-lg font-bold text-slate-800">AI 均衡餐盤繪圖機</h3>
                                <p class="text-xs text-slate-500">讓 Gemini AI 根據你的喜好畫出精美的健康餐盤！</p>
                            </div>
                        </div>

                        <input type="text" id="imagePromptInput" class="w-full p-3 border border-slate-200 rounded-2xl focus:ring-2 focus:ring-amber-400 focus:outline-none text-sm" placeholder="輸入想加入的食物，例如：香煎鮭魚、花椰菜、五穀飯、香蕉">

                        <button onclick="generateMealImageWithGemini()" id="generateImgBtn" class="w-full bg-amber-500 hover:bg-amber-600 text-white font-bold py-2.5 px-4 rounded-xl transition text-sm flex items-center justify-center gap-2">
                            <i class="fa-solid fa-palette"></i> 生成我的專屬營養餐盤
                        </button>
                    </div>

                    <!-- Image Preview Area -->
                    <div id="imageResultContainer" class="mt-4 bg-slate-50 rounded-2xl border-2 border-dashed border-slate-200 p-4 text-center min-h-[200px] flex items-center justify-center">
                        <span class="text-xs text-slate-400">點擊按鈕，生成獨一無二的 AI 兒童健康餐盤插圖！</span>
                    </div>
                </div>
            </div>
        </section>

        <section class="bg-emerald-900 text-white rounded-3xl p-6 shadow-xl">
            <h3 class="text-lg font-bold mb-4 flex items-center gap-2">
                <i class="fa-solid fa-book-open text-amber-400"></i> 六大類食物與重點整理
            </h3>
            <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4 text-sm" id="knowledgeGrid"><div class="bg-emerald-800/60 rounded-2xl p-4 border border-emerald-700/80 space-y-2">
                    <div class="flex items-center justify-between">
                        <div class="font-bold text-amber-300 flex items-center gap-1.5">
                            <span>🍚</span> 全穀雜糧類
                        </div>
                        <span class="text-xs bg-emerald-700 px-2 py-0.5 rounded text-emerald-100">3 ～ 4 碗</span>
                    </div>
                    <p class="text-xs text-emerald-100/90 leading-relaxed">如米飯、麵條、地瓜、玉米、土司。提供主要熱量與維生素B群。</p>
                </div><div class="bg-emerald-800/60 rounded-2xl p-4 border border-emerald-700/80 space-y-2">
                    <div class="flex items-center justify-between">
                        <div class="font-bold text-amber-300 flex items-center gap-1.5">
                            <span>🥦</span> 蔬菜類
                        </div>
                        <span class="text-xs bg-emerald-700 px-2 py-0.5 rounded text-emerald-100">3 ～ 4 份</span>
                    </div>
                    <p class="text-xs text-emerald-100/90 leading-relaxed">包含深綠色蔬菜、蘿蔔、菇類等，含有豐富膳食纖維與維生素。</p>
                </div><div class="bg-emerald-800/60 rounded-2xl p-4 border border-emerald-700/80 space-y-2">
                    <div class="flex items-center justify-between">
                        <div class="font-bold text-amber-300 flex items-center gap-1.5">
                            <span>🍎</span> 水果類
                        </div>
                        <span class="text-xs bg-emerald-700 px-2 py-0.5 rounded text-emerald-100">3 ～ 4 份</span>
                    </div>
                    <p class="text-xs text-emerald-100/90 leading-relaxed">蘋果、香蕉、葡萄、鳳梨等，每餐建議拳頭大，富含維生素C。</p>
                </div><div class="bg-emerald-800/60 rounded-2xl p-4 border border-emerald-700/80 space-y-2">
                    <div class="flex items-center justify-between">
                        <div class="font-bold text-amber-300 flex items-center gap-1.5">
                            <span>🍗</span> 豆魚蛋肉類
                        </div>
                        <span class="text-xs bg-emerald-700 px-2 py-0.5 rounded text-emerald-100">6 份</span>
                    </div>
                    <p class="text-xs text-emerald-100/90 leading-relaxed">豆腐、鮮魚、雞蛋、肉類等，補充身體成長所需的優質蛋白質。</p>
                </div><div class="bg-emerald-800/60 rounded-2xl p-4 border border-emerald-700/80 space-y-2">
                    <div class="flex items-center justify-between">
                        <div class="font-bold text-amber-300 flex items-center gap-1.5">
                            <span>🥛</span> 乳品類
                        </div>
                        <span class="text-xs bg-emerald-700 px-2 py-0.5 rounded text-emerald-100">1.5 杯（1杯240毫升）</span>
                    </div>
                    <p class="text-xs text-emerald-100/90 leading-relaxed">牛奶、優格、起司，提供優質蛋白質與生長發育關鍵的鈣質。</p>
                </div><div class="bg-emerald-800/60 rounded-2xl p-4 border border-emerald-700/80 space-y-2">
                    <div class="flex items-center justify-between">
                        <div class="font-bold text-amber-300 flex items-center gap-1.5">
                            <span>🥑</span> 油脂與堅果種子類
                        </div>
                        <span class="text-xs bg-emerald-700 px-2 py-0.5 rounded text-emerald-100">油脂4～5茶匙 及 堅果種子類1份</span>
                    </div>
                    <p class="text-xs text-emerald-100/90 leading-relaxed">包含烹調用油與堅果類。烹調用油已含在菜餚中，不需另外攝取。</p>
                </div></div>
        </section>

    </main>

    <footer class="bg-slate-800 text-slate-400 text-center py-4 text-xs border-t border-slate-700">
        <p>依據衛生福利部國民健康署 3～6年級學童一日飲食建議量設計</p>
    </footer>

    <script>
        // Data derived strictly from the provided image/text source
        const nutritionData = [
            {
                id: 'grains',
                name: '全穀雜糧類',
                portion: '3 ～ 4 碗',
                icon: '🍚',
                color: 'bg-amber-100 border-amber-300 text-amber-900',
                desc: '如米飯、麵條、地瓜、玉米、土司。提供主要熱量與維生素B群。'
            },
            {
                id: 'veggies',
                name: '蔬菜類',
                portion: '3 ～ 4 份',
                icon: '🥦',
                color: 'bg-green-100 border-green-300 text-green-900',
                desc: '包含深綠色蔬菜、蘿蔔、菇類等，含有豐富膳食纖維與維生素。'
            },
            {
                id: 'fruits',
                name: '水果類',
                portion: '3 ～ 4 份',
                icon: '🍎',
                color: 'bg-orange-100 border-orange-300 text-orange-900',
                desc: '蘋果、香蕉、葡萄、鳳梨等，每餐建議拳頭大，富含維生素C。'
            },
            {
                id: 'protein',
                name: '豆魚蛋肉類',
                portion: '6 份',
                icon: '🍗',
                color: 'bg-rose-100 border-rose-300 text-rose-900',
                desc: '豆腐、鮮魚、雞蛋、肉類等，補充身體成長所需的優質蛋白質。'
            },
            {
                id: 'dairy',
                name: '乳品類',
                portion: '1.5 杯（1杯240毫升）',
                icon: '🥛',
                color: 'bg-blue-100 border-blue-300 text-blue-900',
                desc: '牛奶、優格、起司，提供優質蛋白質與生長發育關鍵的鈣質。'
            },
            {
                id: 'oils',
                name: '油脂與堅果種子類',
                portion: '油脂4～5茶匙 及 堅果種子類1份',
                icon: '🥑',
                color: 'bg-teal-100 border-teal-300 text-teal-900',
                desc: '包含烹調用油與堅果類。烹調用油已含在菜餚中，不需另外攝取。'
            }
        ];

        // Quiz Questions
        const quizData = [
            {
                q: "根據指南，3～6年級學童一日建議的「豆魚蛋肉類」攝取量是多少？",
                options: ["3～4 份", "6 份", "1.5 杯", "4～5 茶匙"],
                answer: 1,
                explanation: "豆魚蛋肉類建議一日攝取6份，提供肌肉發育所需的蛋白質。"
            },
            {
                q: "烹調食材用到的「油脂 4～5 茶匙」，還需要額外特別喝油補足嗎？",
                options: ["需要另外喝油", "不需要，已經包含在烹調食材的用油中", "要改成吃奶油", "看心情決定"],
                answer: 1,
                explanation: "指南明確指出：油脂4～5茶匙已包含在烹飪食材的用油中，不需另外攝取！"
            },
            {
                q: "均衡飲食小叮嚀中，每餐水果的份量建議多大？",
                options: ["巴掌大", "拳頭大", "一臉大", "無限量吃"],
                answer: 1,
                explanation: "口訣：『每餐水果拳頭大』，好記又能掌握適當份量！"
            },
            {
                q: "乳品類每日建議攝取 1.5 杯，一杯約是多少毫升？",
                options: ["100 毫升", "240 毫升", "500 毫升", "1000 毫升"],
                answer: 1,
                explanation: "1 杯乳品類標準量為 240 毫升。"
            }
        ];

        // Game State Variables
        let selectedCategory = null;
        let selectedPortion = null;
        let score = 0;
        let matchedCount = 0;
        let currentQuizIndex = 0;

        window.onload = function() {
            initMatchingGame();
            renderKnowledgeBase();
            renderQuiz();
        };

        // Shuffle helper
        function shuffle(array) {
            return [...array].sort(() => Math.random() - 0.5);
        }

        // Initialize Matching Game Cards
        function initMatchingGame() {
            const categoryContainer = document.getElementById('categoryCards');
            const portionContainer = document.getElementById('portionCards');
            
            categoryContainer.innerHTML = '';
            portionContainer.innerHTML = '';

            const shuffledCategories = shuffle(nutritionData);
            const shuffledPortions = shuffle(nutritionData);

            shuffledCategories.forEach(item => {
                const card = document.createElement('div');
                card.id = `cat-${item.id}`;
                card.className = `p-4 rounded-2xl border-2 border-slate-200 bg-white cursor-pointer bounce-hover transition flex items-center justify-between card-shadow`;
                card.onclick = () => selectCategory(item.id);
                card.innerHTML = `
                    <div class="flex items-center space-x-3">
                        <span class="text-2xl">${item.icon}</span>
                        <span class="font-bold text-slate-800">${item.name}</span>
                    </div>
                    <i class="fa-regular fa-circle-check text-slate-300 text-xl status-icon"></i>
                `;
                categoryContainer.appendChild(card);
            });

            shuffledPortions.forEach(item => {
                const card = document.createElement('div');
                card.id = `por-${item.id}`;
                card.className = `p-4 rounded-2xl border-2 border-slate-200 bg-white cursor-pointer bounce-hover transition flex items-center justify-between card-shadow`;
                card.onclick = () => selectPortion(item.id);
                card.innerHTML = `
                    <div class="font-bold text-blue-900">${item.portion}</div>
                    <i class="fa-regular fa-circle-check text-slate-300 text-xl status-icon"></i>
                `;
                portionContainer.appendChild(card);
            });
        }

        function selectCategory(id) {
            // Remove previous selections
            document.querySelectorAll('#categoryCards > div').forEach(c => c.classList.remove('selected-card'));
            
            selectedCategory = id;
            const card = document.getElementById(`cat-${id}`);
            if (card && !card.classList.contains('matched-card')) {
                card.classList.add('selected-card');
            }
            checkMatch();
        }

        function selectPortion(id) {
            document.querySelectorAll('#portionCards > div').forEach(c => c.classList.remove('selected-card'));

            selectedPortion = id;
            const card = document.getElementById(`por-${id}`);
            if (card && !card.classList.contains('matched-card')) {
                card.classList.add('selected-card');
            }
            checkMatch();
        }

        function checkMatch() {
            if (selectedCategory && selectedPortion) {
                if (selectedCategory === selectedPortion) {
                    // Match Correct
                    const catCard = document.getElementById(`cat-${selectedCategory}`);
                    const porCard = document.getElementById(`por-${selectedPortion}`);

                    catCard.className += ' matched-card';
                    porCard.className += ' matched-card';

                    catCard.querySelector('.status-icon').className = 'fa-solid fa-circle-check text-green-600 text-xl';
                    porCard.querySelector('.status-icon').className = 'fa-solid fa-circle-check text-green-600 text-xl';

                    score += 20;
                    matchedCount++;

                    updateScore();

                    if (matchedCount === nutritionData.length) {
                        triggerWin();
                    }
                } else {
                    // Match Failed Animation
                    const catCard = document.getElementById(`cat-${selectedCategory}`);
                    const porCard = document.getElementById(`por-${selectedPortion}`);
                    
                    catCard.classList.add('border-red-400', 'bg-red-50');
                    porCard.classList.add('border-red-400', 'bg-red-50');

                    setTimeout(() => {
                        catCard.classList.remove('border-red-400', 'bg-red-50', 'selected-card');
                        porCard.classList.remove('border-red-400', 'bg-red-50', 'selected-card');
                    }, 500);
                }

                selectedCategory = null;
                selectedPortion = null;
            }
        }

        function updateScore() {
            document.getElementById('scoreDisplay').innerText = score;
            document.getElementById('matchedDisplay').innerText = `${matchedCount} / ${nutritionData.length}`;
        }

        function resetGame() {
            selectedCategory = null;
            selectedPortion = null;
            score = 0;
            matchedCount = 0;
            updateScore();
            initMatchingGame();
        }

        function triggerWin() {
            confetti({
                particleCount: 100,
                spread: 70,
                origin: { y: 0.6 }
            });

            setTimeout(() => {
                alert(`恭喜你完成所有配對！獲得高分：${score} 分！ 🎉\n快去挑戰營養學堂測驗吧！`);
            }, 300);
        }

        function switchTab(tab) {
            const gameSec = document.getElementById('gameSection');
            const quizSec = document.getElementById('quizSection');
            const aiSec = document.getElementById('aiSection');

            const tabGameBtn = document.getElementById('tabGameBtn');
            const tabQuizBtn = document.getElementById('tabQuizBtn');
            const tabAiBtn = document.getElementById('tabAiBtn');

            gameSec.classList.add('hidden');
            quizSec.classList.add('hidden');
            aiSec.classList.add('hidden');

            tabGameBtn.className = "py-3 px-6 text-sm font-bold border-b-4 border-transparent text-slate-500 hover:text-slate-700 bg-slate-100 rounded-t-xl transition";
            tabQuizBtn.className = "py-3 px-6 text-sm font-bold border-b-4 border-transparent text-slate-500 hover:text-slate-700 bg-slate-100 rounded-t-xl transition";
            tabAiBtn.className = "py-3 px-6 text-sm font-bold border-b-4 border-transparent text-slate-500 hover:text-slate-700 bg-slate-100 rounded-t-xl transition";

            if (tab === 'game') {
                gameSec.classList.remove('hidden');
                tabGameBtn.className = "py-3 px-6 text-sm font-bold border-b-4 border-emerald-600 text-emerald-700 bg-white rounded-t-xl transition";
            } else if (tab === 'quiz') {
                quizSec.classList.remove('hidden');
                tabQuizBtn.className = "py-3 px-6 text-sm font-bold border-b-4 border-emerald-600 text-emerald-700 bg-white rounded-t-xl transition";
            } else if (tab === 'ai') {
                aiSec.classList.remove('hidden');
                tabAiBtn.className = "py-3 px-6 text-sm font-bold border-b-4 border-purple-600 text-purple-700 bg-white rounded-t-xl transition";
            }
        }

        let latestAiAdviceText = "";

        // 1. LLM API Integration - Diet Analysis
        async function analyzeDietWithGemini() {
            const userInput = document.getElementById('userInputMeal').value.trim();
            const outputBox = document.getElementById('aiAnalysisOutput');
            const btn = document.getElementById('analyzeBtn');

            if (!userInput) {
                alert("請先輸入你今天吃了什麼食物喔！");
                return;
            }

            btn.disabled = true;
            btn.innerHTML = `<i class="fa-solid fa-circle-notch fa-spin"></i> AI 評估中...`;
            outputBox.classList.remove('hidden');
            outputBox.innerHTML = '<span class="text-purple-600"><i class="fa-solid fa-spinner fa-spin mr-1"></i> Gemini AI 營養師正在分析你的飲食內容...</span>';

            const systemPrompt = "你是一位親切、有耐心的國小兒童營養師。請依據中華民國國民健康署『3-6年級兒童每日飲食指南』規範（全穀雜糧3-4碗, 蔬菜3-4份, 水果3-4份, 豆魚蛋肉6份, 乳品1.5杯, 油脂4-5茶匙與堅果種子1份）評估學童的菜單。請用親切熱情的語氣，列出優點，並給予1~2點具體改善建議。字數控制在150字以內。";
            const apiKey = "";
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;

            const payload = {
                contents: [{ parts: [{ text: `我今天是國小學生，我今天吃了：${userInput}` }] }],
                systemInstruction: { parts: [{ text: systemPrompt }] }
            };

            try {
                const response = await fetch(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });
                const result = await response.json();
                const text = result?.candidates?.[0]?.content?.parts?.[0]?.text;

                if (text) {
                    latestAiAdviceText = text;
                    outputBox.innerHTML = `<strong>🥗 AI 營養師的建議：</strong><br>${text}`;
                    document.getElementById('speakAiBtn').classList.remove('hidden');
                } else {
                    outputBox.innerText = "無法取得分析結果，請稍微再試一次。";
                }
            } catch (err) {
                console.error("Gemini API Error:", err);
                outputBox.innerText = "連線發生錯誤，請稍後再試。";
            } finally {
                btn.disabled = false;
                btn.innerHTML = `<i class="fa-solid fa-sparkles"></i> AI 營養健檢`;
            }
        }

        // 2. Image Generation API Integration - Healthy Plate Illustration
        async function generateMealImageWithGemini() {
            const promptInput = document.getElementById('imagePromptInput').value.trim() || "五穀飯、烤雞腿、燙青菜、切片蘋果與牛奶";
            const container = document.getElementById('imageResultContainer');
            const btn = document.getElementById('generateImgBtn');

            btn.disabled = true;
            btn.innerHTML = `<i class="fa-solid fa-palette fa-spin"></i> 生成中...`;
            container.innerHTML = `
                <div class="space-y-2 py-6">
                    <i class="fa-solid fa-compass-drafting text-2xl text-amber-500 animate-bounce"></i>
                    <p class="text-xs text-slate-500">Gemini AI 正在繪製營養滿滿的餐盤...請稍候！</p>
                </div>
            `;

            const fullPrompt = `A cute, colorful, high-quality 3D digital artwork illustration of a balanced kids meal plate containing: ${promptInput}. Pixar style, happy, vibrant colors, educational layout.`;
            const apiKey = "";
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3.1-flash-lite-image:generateContent?key=${apiKey}`;

            const payload = {
                contents: [{ parts: [{ text: fullPrompt }] }],
                generationConfig: {
                    responseModalities: ['TEXT', 'IMAGE']
                }
            };

            try {
                const response = await fetch(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });

                const result = await response.json();
                const base64Data = result?.candidates?.[0]?.content?.parts?.find(p => p.inlineData)?.inlineData?.data;

                if (base64Data) {
                    container.innerHTML = `
                        <div class="space-y-2">
                            <img src="data:image/png;base64,${base64Data}" alt="AI餐盤插圖" class="w-full h-auto rounded-2xl shadow-md border border-amber-200">
                            <p class="text-xs text-slate-500">✨ AI 繪製餐盤：${promptInput}</p>
                        </div>
                    `;
                } else {
                    container.innerHTML = '<span class="text-xs text-red-500">繪圖失敗，請稍後重試。</span>';
                }
            } catch (err) {
                console.error("Gemini Image API Error:", err);
                container.innerHTML = '<span class="text-xs text-red-500">圖片生成發生錯誤。</span>';
            } finally {
                btn.disabled = false;
                btn.innerHTML = `<i class="fa-solid fa-palette"></i> 生成我的專屬營養餐盤`;
            }
        }

        // 3. Audio TTS Integration for AI Advice
        async function speakAiAdvice() {
            if (!latestAiAdviceText) return;

            const btn = document.getElementById('speakAiBtn');
            const originalHTML = btn.innerHTML;
            btn.disabled = true;
            btn.innerHTML = `<i class="fa-solid fa-spinner fa-spin"></i> 載入語音...`;

            try {
                const apiKey = "";
                const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-tts:generateContent?key=${apiKey}`;

                const payload = {
                    contents: [{ parts: [{ text: `Say warmly: ${latestAiAdviceText}` }] }],
                    generationConfig: {
                        responseModalities: ["AUDIO"],
                        speechConfig: {
                            voiceConfig: {
                                prebuiltVoiceConfig: { voiceName: "Puck" }
                            }
                        }
                    },
                    model: "gemini-2.5-flash-preview-tts"
                };

                const response = await fetch(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });

                const result = await response.json();
                const part = result?.candidates?.[0]?.content?.parts?.[0];
                const audioData = part?.inlineData?.data;
                const mimeType = part?.inlineData?.mimeType;

                if (audioData && mimeType) {
                    const sampleRateMatch = mimeType.match(/rate=(\d+)/);
                    const sampleRate = sampleRateMatch ? parseInt(sampleRateMatch[1], 10) : 24000;
                    
                    const pcm16 = new Int16Array(base64ToArrayBuffer(audioData));
                    const wavBlob = pcmToWav(pcm16, sampleRate);
                    const audioUrl = URL.createObjectURL(wavBlob);

                    const audio = new Audio(audioUrl);
                    audio.play();
                }
            } catch (err) {
                console.error("TTS Error:", err);
            } finally {
                btn.disabled = false;
                btn.innerHTML = originalHTML;
            }
        }

        function renderQuiz() {
            const quizCard = document.getElementById('quizCard');
            const quizProgress = document.getElementById('quizProgress');

            if (currentQuizIndex >= quizData.length) {
                quizCard.innerHTML = `
                    <div class="text-center py-8 space-y-4">
                        <div class="text-5xl">🏆</div>
                        <h4 class="text-2xl font-bold text-emerald-700">測驗完成！</h4>
                        <p class="text-slate-600">你已經完整掌握兒童每日飲食指南的營養知識囉！</p>
                        <button onclick="restartQuiz()" class="bg-emerald-600 hover:bg-emerald-500 text-white font-bold py-2 px-6 rounded-full transition shadow">
                            再測一次
                        </button>
                    </div>
                `;
                quizProgress.innerText = `測驗完成`;
                return;
            }

            const q = quizData[currentQuizIndex];
            quizProgress.innerText = `問題 ${currentQuizIndex + 1} / ${quizData.length}`;

            let optionsHTML = '';
            q.options.forEach((opt, idx) => {
                optionsHTML += `
                    <button onclick="checkAnswer(${idx})" class="w-full text-left p-3.5 rounded-xl border border-slate-200 hover:border-emerald-500 hover:bg-emerald-50 font-semibold text-slate-700 transition flex items-center justify-between">
                        <span>${idx + 1}. ${opt}</span>
                        <i class="fa-regular fa-circle text-slate-300"></i>
                    </button>
                `;
            });

            quizCard.innerHTML = `
                <div class="text-base md:text-lg font-bold text-slate-800 mb-2">${q.q}</div>
                <div class="space-y-2.5">${optionsHTML}</div>
                <div id="quizFeedback" class="hidden mt-4 p-3.5 rounded-xl text-sm font-medium"></div>
            `;
        }

        function checkAnswer(selectedIdx) {
            const q = quizData[currentQuizIndex];
            const feedback = document.getElementById('quizFeedback');
            
            feedback.classList.remove('hidden');

            if (selectedIdx === q.answer) {
                feedback.className = "mt-4 p-3.5 rounded-xl text-sm font-medium bg-emerald-100 text-emerald-800 border border-emerald-300";
                feedback.innerHTML = `<i class="fa-solid fa-circle-check text-emerald-600 mr-1"></i> 答對了！ ${q.explanation}`;
                score += 10;
                updateScore();
            } else {
                feedback.className = "mt-4 p-3.5 rounded-xl text-sm font-medium bg-rose-100 text-rose-800 border border-rose-300";
                feedback.innerHTML = `<i class="fa-solid fa-circle-xmark text-rose-600 mr-1"></i> 答錯囉！標準答案是「${q.options[q.answer]}」。${q.explanation}`;
            }

            setTimeout(() => {
                currentQuizIndex++;
                renderQuiz();
            }, 2500);
        }

        function restartQuiz() {
            currentQuizIndex = 0;
            renderQuiz();
        }

        function renderKnowledgeBase() {
            const grid = document.getElementById('knowledgeGrid');
            grid.innerHTML = '';

            nutritionData.forEach(item => {
                const card = document.createElement('div');
                card.className = "bg-emerald-800/60 rounded-2xl p-4 border border-emerald-700/80 space-y-2";
                card.innerHTML = `
                    <div class="flex items-center justify-between">
                        <div class="font-bold text-amber-300 flex items-center gap-1.5">
                            <span>${item.icon}</span> ${item.name}
                        </div>
                        <span class="text-xs bg-emerald-700 px-2 py-0.5 rounded text-emerald-100">${item.portion}</span>
                    </div>
                    <p class="text-xs text-emerald-100/90 leading-relaxed">${item.desc}</p>
                `;
                grid.appendChild(card);
            });
        }

        async function speakGuideSummary() {
            const btn = document.getElementById('ttsInfoBtn');
            const originalHTML = btn.innerHTML;
            btn.innerHTML = `<i class="fa-solid fa-spinner fa-spin"></i> 載入語音中...`;
            btn.disabled = true;

            const textToSpeechPrompt = " Say cheerfully: 衛生福利部建議三到六年級學童每日飲食建議量：全穀雜糧類三到四碗，蔬菜類三到四份，水果類三到四份，豆魚蛋肉類六份，乳品類一點五杯，油脂四到五茶匙及堅果種子類一份。均衡飲食，健康成長！";

            try {
                const apiKey = "";
                const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-tts:generateContent?key=${apiKey}`;

                const payload = {
                    contents: [{ parts: [{ text: textToSpeechPrompt }] }],
                    generationConfig: {
                        responseModalities: ["AUDIO"],
                        speechConfig: {
                            voiceConfig: {
                                prebuiltVoiceConfig: { voiceName: "Kore" }
                            }
                        }
                    },
                    model: "gemini-2.5-flash-preview-tts"
                };

                const response = await fetch(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });

                const result = await response.json();
                const part = result?.candidates?.[0]?.content?.parts?.[0];
                const audioData = part?.inlineData?.data;
                const mimeType = part?.inlineData?.mimeType;

                if (audioData && mimeType) {
                    const sampleRateMatch = mimeType.match(/rate=(\d+)/);
                    const sampleRate = sampleRateMatch ? parseInt(sampleRateMatch[1], 10) : 24000;
                    
                    const pcm16 = new Int16Array(base64ToArrayBuffer(audioData));
                    const wavBlob = pcmToWav(pcm16, sampleRate);
                    const audioUrl = URL.createObjectURL(wavBlob);

                    const audio = new Audio(audioUrl);
                    audio.play();
                } else {
                    alert("無法載入語音，請稍微再試一次！");
                }
            } catch (err) {
                console.error("TTS request error:", err);
                alert("語音生成發生錯誤。");
            } finally {
                btn.innerHTML = originalHTML;
                btn.disabled = false;
            }
        }

        // Helper: Convert Base64 to ArrayBuffer
        function base64ToArrayBuffer(base64) {
            const binaryString = window.atob(base64);
            const len = binaryString.length;
            const bytes = new Uint8Array(len);
            for (let i = 0; i < len; i++) {
                bytes[i] = binaryString.charCodeAt(i);
            }
            return bytes.buffer;
        }

        // Helper: PCM Int16 to WAV Blob Converter
        function pcmToWav(pcmData, sampleRate) {
            const buffer = new ArrayBuffer(44 + pcmData.length * 2);
            const view = new DataView(buffer);

            // RIFF chunk descriptor
            writeString(view, 0, 'RIFF');
            view.setUint32(4, 36 + pcmData.length * 2, true);
            writeString(view, 8, 'WAVE');

            // FMT sub-chunk
            writeString(view, 12, 'fmt ');
            view.setUint32(16, 16, true); // Subchunk1Size
            view.setUint16(20, 1, true);  // AudioFormat (PCM)
            view.setUint16(22, 1, true);  // NumChannels (1: Mono)
            view.setUint32(24, sampleRate, true); // SampleRate
            view.setUint32(28, sampleRate * 2, true); // ByteRate
            view.setUint16(32, 2, true);  // BlockAlign
            view.setUint16(34, 16, true); // BitsPerSample

            // data sub-chunk
            writeString(view, 36, 'data');
            view.setUint32(40, pcmData.length * 2, true);

            // Write PCM audio data
            let offset = 44;
            for (let i = 0; i < pcmData.length; i++, offset += 2) {
                view.setInt16(offset, pcmData[i], true);
            }

            return new Blob([buffer], { type: 'audio/wav' });
        }

        function writeString(view, offset, string) {
            for (let i = 0; i < string.length; i++) {
                view.setUint8(offset + i, string.charCodeAt(i));
            }
        }

        // Helper: Package and Download current HTML as a standalone file
        function downloadWebpage() {
            const htmlContent = '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
            const blob = new Blob([htmlContent], { type: 'text/html;charset=utf-8' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = '兒童每日飲食指南配對遊戲.html';
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
        }
    </script>

</body></html>
