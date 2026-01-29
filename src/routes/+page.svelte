<script>
    let activeTab = 'Corporate';

    // --- Form Data ---
    let formData = {
        clientId: '',
        applicationId: '',
        clientName: '',
        baseId: '',
        clientType: '',
        segmentType: '',
        subSegmentType: '',
        clientClassification: '',
        companyName: '',
        lineOfBusinessMoreInfo: '',
        natureOfBusiness: '',
        identificationType: '',
        registrationNo: '',
        registeredAt: '',
        businessStartedYear: '',
        noOfEmployees: '',
        lineOfBusiness: '',
        dateOfRegistration: '',
        registeredOffice: '',
        comments: '',
        website: '',
        openedBy: '',
        openedOn: '',
        relationshipManager: '',
        tinNumber: ''
    };

    let btsData = {
        status: 'Active',
        createdBy: 'System',
        createdOn: '2026-01-29',
        openDate: '2026-01-29',
        modifiedBy: 'System',
        modifiedOn: '2026-01-29',
        closedDate: '',
        supervisedBy: 'Manager',
        supervisedOn: '2026-01-29'
    };

    let addressData = {
        residentialAddress: '',
        businessAddress: '',
        officeAddress: '',
        mailingAddress: '',
        homeCountyAddress: '',
        address2: '',
        country: '',
        region: '',
        district: '',
        ward: '',
        street: '',
        zipCode: '',
        phoneWork: '',
        phoneHome: '',
        faxNo: '',
        landmark: '',
        mobile: '',
        emailId: ''
    };


    let specialOffers = {
        canSendGreetings: false,
        canSendAssociateOffer: false,
        canSendOurOffers: false,
        statementOnline: false,
        mobileAlert: false
    };

    let errors = {
        formData: {},
        addressData: {}
    };


    const tabs = ['Corporate', 'Address', 'Special Offers', "Directors' Details"];

    // Tab navigation functions
    function goToPreviousTab() {
        const currentIndex = tabs.indexOf(activeTab);
        if (currentIndex > 0) {
            activeTab = tabs[currentIndex - 1];
        }
    }

    function goToNextTab() {
        const currentIndex = tabs.indexOf(activeTab);
        if (currentIndex < tabs.length - 1) {
            activeTab = tabs[currentIndex + 1];
        }
    }

    // Keyboard shortcuts
    function handleKeyDown(event) {
        // Ctrl/Cmd + S to save
        if ((event.ctrlKey || event.metaKey) && event.key === 's') {
            event.preventDefault();
            if (isFormValid) {
                saveFormData();
            }
        }
        // Ctrl/Cmd + Arrow keys for tab navigation
        if ((event.ctrlKey || event.metaKey) && event.key === 'ArrowLeft') {
            event.preventDefault();
            goToPreviousTab();
        }
        if ((event.ctrlKey || event.metaKey) && event.key === 'ArrowRight') {
            event.preventDefault();
            goToNextTab();
        }
    }

    // --- Dummy Backend API ---
    function fakeFetch(data, delay = 500) {
        return new Promise((resolve) => {
        console.log('[API] Fetching data...', data);
        setTimeout(() => {
            console.log('[API] Response:', data);
            resolve(data);
        }, delay);
        });
    }

    function fakeSave(data, delay = 500) {
        return new Promise((resolve) => {
        console.log('[API] Saving data...', data);
        setTimeout(() => {
            console.log('[API] Save completed', data);
            resolve({ success: true });
        }, delay);
        });
    }

    function fakeSearch(field, value) {
        console.log(`[API] Searching for ${field} with value "${value}"`);
        return fakeFetch({ results: [] });
    }

    // --- Actions ---
    function handleSearch(field) {
        let value = formData[field.toLowerCase().replace(/\s/g,'')] || '';
        console.log(`[LOG] Searching ${field} with value: ${value}`);
        fakeSearch(field, value).then(res => {
        console.log(`[LOG] Search results for ${field}:`, res.results);
        alert(`No results found for ${field} (dummy)`); 
        });
    }

    function handleSave() {
        console.log('[LOG] Saving form data...');
        const payload = {
        formData,
        addressData,
        specialOffers
        };
        fakeSave(payload).then(res => {
        if (res.success) {
            console.log('[LOG] Save successful');
            alert('Data saved successfully (dummy)');
        } else {
            console.warn('[LOG] Save failed');
        }
        });
    }

    function handleCancel() {
        console.log('[LOG] Cancel clicked, resetting form to defaults...');
        // Reset all fields
        formData = {
            clientId: '',
            applicationId: '',
            clientName: '',
            baseId: '',
            clientType: '',
            segmentType: '',
            subSegmentType: '',
            clientClassification: '',
            companyName: '',
            lineOfBusinessMoreInfo: '',
            natureOfBusiness: '',
            identificationType: '',
            registrationNo: '',
            registeredAt: '',
            businessStartedYear: '',
            noOfEmployees: '',
            lineOfBusiness: '',
            dateOfRegistration: '',
            registeredOffice: '',
            comments: '',
            website: '',
            openedBy: '',
            openedOn: '',
            relationshipManager: '',
            tinNumber: ''
        };

        addressData = {
            residentialAddress: '',
            businessAddress: '',
            officeAddress: '',
            mailingAddress: '',
            homeCountyAddress: '',
            address2: '',
            country: '',
            region: '',
            district: '',
            ward: '',
            street: '',
            zipCode: '',
            phoneWork: '',
            phoneHome: '',
            faxNo: '',
            landmark: '',
            mobile: '',
            emailId: ''
        };

        specialOffers = {
            canSendGreetings: false,
            canSendAssociateOffer: false,
            canSendOurOffers: false,
            statementOnline: false,
            mobileAlert: false
        };

        console.log('[LOG] Form reset completed');
    }

    // --- Dummy Relationship Manager Options ---
    const relationshipManagerOptions = [
        'Alice Johnson',
        'Bob Smith',
        'Charlie Mwangi',
        'Diana Kamau'
    ];

    // --- Dummy Address Data ---
    const countries = ['Kenya', 'Tanzania', 'Uganda'];

    const regionsByCountry = {
        'Kenya': ['Nairobi', 'Mombasa', 'Kisumu'],
        'Tanzania': ['Dar es Salaam', 'Arusha', 'Dodoma'],
        'Uganda': ['Kampala', 'Entebbe', 'Jinja']
    };

    const districtsByRegion = {
        'Nairobi': ['Westlands', 'Kibra', 'Langata'],
        'Mombasa': ['Nyali', 'Kisauni', 'Changamwe'],
        'Kisumu': ['Kisumu East', 'Kisumu West'],
        'Dar es Salaam': ['Ilala', 'Kinondoni', 'Temeke', 'Ubungo'],
        'Arusha': ['Arusha City', 'Meru', 'Karatu'],
        'Dodoma': ['Dodoma Urban', 'Bahi', 'Kondoa'],
        'Kampala': ['Central', 'Makindye', 'Rubaga'],
        'Entebbe': ['Entebbe North', 'Entebbe South'],
        'Jinja': ['Jinja East', 'Jinja West']
    };

    const wardsByDistrict = {
        'Westlands': ['Kangemi', 'Parklands'],
        'Kibra': ['Laini Saba', 'Makina'],
        'Langata': ['Karen', 'Nairobi South'],
        'Nyali': ['Mji Wa Kale', 'Jomo Kenyatta'],
        'Kisauni': ['Kizingo', 'Tudor'],
        'Changamwe': ['Port Reitz', 'Kipevu'],
        'Ilala': ['Kariakoo', 'Upanga', 'Buguruni'],
        'Kinondoni': ['Msasani', 'Mikocheni', 'Sinza'],
        'Temeke': ['Changombe', 'Mbagala'],
        'Ubungo': ['Kimara', 'Sinza'],
        'Central': ['Kampala Central', 'Nakasero'],
        'Makindye': ['Luwafu', 'Kabalagala'],
        'Rubaga': ['Mutundwe', 'Najjera']
    };

    // --- Logging Dropdown Changes ---
    $: if (addressData.country) console.log(`[LOG] Country selected: ${addressData.country}`);
    $: if (addressData.region) console.log(`[LOG] Region selected: ${addressData.region}`);
    $: if (addressData.district) console.log(`[LOG] District selected: ${addressData.district}`);
    $: if (addressData.ward) console.log(`[LOG] Ward selected: ${addressData.ward}`);

    // --- Logging Special Offers ---
    $: console.log('[LOG] Special Offers state:', specialOffers);

    // --- Fetch Directors on tab open ---
    $: if (activeTab === "Directors' Details") {
        console.log('[LOG] Directors tab opened, fetching records...');
        fakeFetch([]).then(data => {
        console.log('[LOG] Directors data:', data);
        });
    }

    // Make isFormValid explicitly depend on formData and addressData so it updates when they change
    $: isFormValid = (formData, addressData, validateMandatoryFields().length === 0 && !isFormEmpty());

    

    // --- Dropdown Options ---
    const clientTypeOptions = ['Enterprises', 'SMEs', 'Individual', 'Government'];
    const segmentTypeOptions = ['Corporate', 'Private', 'Public', 'Non-Profit'];
    const subSegmentTypeOptions = ['Public Limited Company', 'Private Limited Company', 'Partnership', 'Sole Proprietorship'];

    // --- Dummy Modal Implementation ---
    let showModal = false;
    let modalTitle = '';
    let modalContent = '';
    let modalType = 'info'; // 'info' | 'success' | 'error'

    function openModal(title, content, type = 'info') {
        modalTitle = title;
        modalContent = content;
        modalType = type;
        showModal = true;
        console.log(`[LOG] Modal opened: ${title}`);
    }

    function closeModal() {
        showModal = false;
        console.log('[LOG] Modal closed');
    }

    // Dummy backend functions
    async function saveFormData() {
        // 1️⃣ Check if the entire form is empty
        if (isFormEmpty()) {
            openModal(
                'Save Blocked',
                'Form is empty. Please enter some data before saving.',
                'error'
            );
            console.warn('[Backend] Save blocked: form is empty');
            return;
        }

        // 2️⃣ Validate mandatory fields
        const missingFields = validateMandatoryFields();

        if (missingFields.length > 0) {
            openModal(
                'Save Failed',
                `Cannot save form. Please fill all mandatory fields: ${missingFields.join(', ')}`,
                'error'
            );
            console.warn('[Backend] Save blocked, missing mandatory fields:', missingFields);
            return;
        }

        // 3️⃣ Proceed with save
        console.log('[Backend] Saving form data...', formData, addressData, specialOffers);
        await fakeDelay(800); // simulate delay
        
        // Clear errors after successful save
        errors.formData = {};
        errors.addressData = {};
        
        openModal('Save Successful', 'Form data has been saved successfully! Page will reload.', 'success');
        
        // Reload page after showing success message
        setTimeout(() => {
            window.location.reload();
        }, 2000);
    }




    async function cancelForm() {
        // Check if form has any data before canceling
        if (!isFormEmpty()) {
            const confirmCancel = confirm('You have unsaved changes. Are you sure you want to cancel and lose all data?');
            if (!confirmCancel) {
                return;
            }
        }
        
        console.log('[Backend] Cancel action triggered');
        handleCancel(); // Use existing reset function
        await fakeDelay(400);
        openModal('Cancelled', 'Form has been reset. All changes discarded.', 'info');
    }

    async function addDirector() {
        console.log('[Backend] Adding new director...');
        await fakeDelay(500);
        openModal("Add Director", "Dummy director record added successfully!", "success");
    }

    async function editSpecialOffers() {
        console.log('[Backend] Editing special offers...');
        await fakeDelay(500);
        openModal("Edit Special Offers", "Dummy special offers updated!", "success");
    }

    function fakeDelay(ms) {
        return new Promise(resolve => setTimeout(resolve, ms));
    }

    function isFormEmpty() {
        // Check if any field in formData has a value
        const hasFormData = Object.values(formData).some(val => val && val.toString().trim() !== '');
        const hasAddressData = Object.values(addressData).some(val => val && val.toString().trim() !== '');
        const hasSpecialOffers = Object.values(specialOffers).some(val => val === true); // only true counts

        return !(hasFormData || hasAddressData || hasSpecialOffers);
    }

    function validateMandatoryFields() {
        const mandatoryFormFields = [
            'clientId',
            'clientName',
            'companyName',
            'natureOfBusiness',
            'identificationType',
            'registrationNo',
            'openedOn',
            'relationshipManager',
            'lineOfBusiness'
        ];

        const mandatoryAddressFields = [
            'residentialAddress',
            'mailingAddress',
            'mobile',
            'country',
            'region',
            'district',
            'ward'
        ];

        errors.formData = {};
        errors.addressData = {};

        let missing = [];

        // ✅ Check formData
        for (const field of mandatoryFormFields) {
            if (!formData[field] || formData[field].toString().trim() === '') {
                missing.push(field);
                errors.formData[field] = true;
            }
        }

        // ✅ Check addressData
        for (const field of mandatoryAddressFields) {
            if (!addressData[field] || addressData[field].toString().trim() === '') {
                missing.push(field);
                errors.addressData[field] = true;
            }
        }

        return missing;
    }

    async function handleRefresh() {
        let logMessages = [];

        if (!isFormEmpty()) {
            const confirmRefresh = confirm(
                'Refreshing will discard any unsaved changes on this tab. Continue?'
            );
            if (!confirmRefresh) return;
            logMessages.push('User confirmed refresh; unsaved changes will be discarded.');
        }

        try {
            if (activeTab === 'Corporate') {
                formData = {
                    clientId: '',
                    applicationId: '',
                    clientName: '',
                    baseId: '',
                    clientType: '',
                    segmentType: '',
                    subSegmentType: '',
                    clientClassification: '',
                    companyName: '',
                    lineOfBusinessMoreInfo: '',
                    natureOfBusiness: '',
                    identificationType: '',
                    registrationNo: '',
                    registeredAt: '',
                    businessStartedYear: '',
                    noOfEmployees: '',
                    lineOfBusiness: '',
                    dateOfRegistration: '',
                    registeredOffice: '',
                    comments: '',
                    website: '',
                    openedBy: '',
                    openedOn: '',
                    relationshipManager: '',
                    tinNumber: ''
                };
                logMessages.push('Corporate data reset successfully.');

            } else if (activeTab === 'Address') {
                addressData = {
                    residentialAddress: '',
                    businessAddress: '',
                    officeAddress: '',
                    mailingAddress: '',
                    homeCountyAddress: '',
                    address2: '',
                    country: '',
                    region: '',
                    district: '',
                    ward: '',
                    street: '',
                    zipCode: '',
                    phoneWork: '',
                    phoneHome: '',
                    faxNo: '',
                    landmark: '',
                    mobile: '',
                    emailId: ''
                };
                logMessages.push('Address data reset successfully.');

            } else if (activeTab === 'Special Offers') {
                specialOffers = {
                    canSendGreetings: false,
                    canSendAssociateOffer: false,
                    canSendOurOffers: false,
                    statementOnline: false,
                    mobileAlert: false
                };
                logMessages.push('Special Offers reset successfully.');

            } else if (activeTab === "Directors' Details") {
                // For dummy, just log that nothing to reset
                logMessages.push("Directors' Details refreshed (dummy).");
            }

            // Optional: validation after refresh
            const missingFields = validateMandatoryFields();
            if (missingFields.length > 0) {
                logMessages.push(`⚠ Missing mandatory fields after refresh: ${missingFields.join(', ')}`);
            }

            openModal(
                'Refresh Completed',
                logMessages.join('\n'),
                'success'
            );

        } catch (error) {
            console.error('[Refresh Error]', error);
            openModal(
                'Refresh Failed',
                `An error occurred during refresh:\n${error.message || error}`,
                'error'
            );
        }
    }

    let toast = {
        show: false,
        message: '',
        type: 'info', // success | info | error
        action: null,
        actionLabel: ''
    };

    function showToastWithAction(
        message,
        action,
        actionLabel = 'OK',
        type = 'info',
        timeout = 5000
        ) {
        toast = {
            show: true,
            message,
            type,
            action,
            actionLabel
        };

        if (timeout) {
            setTimeout(() => {
            toast.show = false;
            }, timeout);
        }
    }


    function fillDummyData() {
        // ---- FORM DATA ----
        formData = {
            ...formData,
            clientId: 'CL-100245',
            applicationId: 'APP-77891',
            clientName: 'Acme Holdings Ltd',
            baseId: 'BASE-009',
            clientType: 'Enterprises',
            segmentType: 'Corporate',
            subSegmentType: 'Public Limited Company',
            clientClassification: 'Tier 1',
            companyName: 'Acme Holdings Limited',
            lineOfBusiness: 'Public Limited',
            lineOfBusinessMoreInfo: 'Manufacturing & Distribution',
            natureOfBusiness: 'Industrial Manufacturing',
            identificationType: 'Certificate of Incorporation',
            registrationNo: 'REG-458923',
            registeredAt: 'Nairobi',
            businessStartedYear: '2015',
            noOfEmployees: '320',
            dateOfRegistration: '2015-06-15',
            registeredOffice: 'Nairobi CBD',
            comments: 'Key corporate client',
            website: 'https://www.acme.co.ke',
            openedBy: 'System Admin',
            openedOn: '2022-03-01',
            relationshipManager: 'Alice Johnson',
            tinNumber: 'TIN-902334'
        };

        // ---- ADDRESS DATA ----
        addressData = {
            residentialAddress: 'Westlands, Nairobi',
            businessAddress: 'Industrial Area',
            officeAddress: 'Acme Towers',
            mailingAddress: 'P.O Box 12345',
            homeCountyAddress: 'Nairobi County',
            address2: '5th Floor',
            country: 'Kenya',
            region: 'Nairobi',
            district: 'Westlands',
            ward: 'Parklands',
            street: 'Ring Road',
            zipCode: '00100',
            phoneWork: '+254 20 1234567',
            phoneHome: '+254 722 555555',
            faxNo: '020-123456',
            landmark: 'Near Sarit Centre',
            mobile: '+254 712 000111',
            emailId: 'info@acme.co.ke'
        };

        showToastWithAction(
            'Dummy data loaded successfully',
            null,
            '',
            'success',
            3000
        );
        console.log('[Backend] Dummy data injected');

        setTimeout(() => {
            console.log(
                'AFTER dummy fill → missing fields:',
                validateMandatoryFields()
            );
        }, 0);

    }



</script>


<div class="bg-gradient-to-br from-slate-400 via-slate-300 to-slate-400 min-h-screen py-10 flex justify-center overflow-hidden" on:keydown={handleKeyDown}>
  <div class="w-[1000px] h-[650px] mt-6 bg-[#eff3f6] border border-slate-500 rounded-sm shadow-2xl flex flex-col overflow-hidden">
    <div class="flex items-center justify-between px-3 py-1.5 bg-gradient-to-b from-[#f0f6fc] to-[#d9e9f7] border-b border-slate-400">
      <div class="flex items-center gap-2">
        <span class="text-[10px] font-semibold text-slate-700">
          Client Registration Form
        </span>
        {#if !isFormEmpty()}
          <span class="text-[9px] px-2 py-0.5 rounded {isFormValid ? 'bg-green-100 text-green-700 border border-green-300' : 'bg-yellow-100 text-yellow-700 border border-yellow-300'}">
            {isFormValid ? '✓ Ready to Save' : '⚠ Missing Fields'}
          </span>
        {/if}
      </div>
      <div class="flex gap-1">
        <button class="title-btn hover:bg-slate-200 transition-colors" title="Refresh" on:click={handleRefresh}>↻</button>
        <button class="title-btn hover:bg-slate-200 transition-colors" title="Minimize">─</button>
        <button class="title-btn-close hover:bg-red-600 transition-colors" title="Close">✕</button>
      </div>
    </div>

    <div class="grid grid-cols-2 gap-5 px-3 py-2 text-[11px] bg-gradient-to-b from-[#f9fafb] to-[#f3f5f7] border-b border-slate-300">
      <div class="space-y-1">
        <div class="row">
          <label class="label-left mandatory-label">Client ID</label>
          <input 
            bind:value={formData.clientId}
            class="input border-slate-400 flex-1 focus:border-blue-500 focus:ring-1 focus:ring-blue-200 transition-all {errors.formData.clientId ? 'border-red-500' : ''}" 
            placeholder="Enter ID" 
          />
          <button 
            class="search-btn" 
            title="Search Client"
            on:click={() => handleSearch('Client ID')}
          >🔍</button>
        </div>

        <div class="row">
          <label class="label-left">Application ID</label>
          <input 
            bind:value={formData.applicationId}
            class="input border-slate-400 flex-1 focus:border-blue-500 focus:ring-1 focus:ring-blue-200 transition-all" 
          />
          <button 
            class="search-btn" 
            title="Search Application"
            on:click={() => handleSearch('Application ID')}
          >🔍</button>
        </div>

        <div class="row">
          <label class="label-left mandatory-label">Client Name</label>
          <input 
            bind:value={formData.clientName}
            class="input border-slate-400 w-full focus:border-blue-500 focus:ring-1 focus:ring-blue-200 transition-all {errors.formData.clientName ? 'border-red-500' : ''}"
            placeholder="Enter name" 
          />
        </div>

        <div class="row">
          <label class="label-left">Base ID</label>
          <input 
            bind:value={formData.baseId}
            class="input border-slate-400 w-full focus:border-blue-500 focus:ring-1 focus:ring-blue-200 transition-all"
          />
          <button 
            class="search-btn" 
            title="Search Base"
            on:click={() => handleSearch('Base ID')}
          >🔍</button>
        </div>
      </div>

      <div class="space-y-1">
        {#each [
            {label: 'Client Type', key: 'clientType', options: clientTypeOptions},
            {label: 'Segment Type', key: 'segmentType', options: segmentTypeOptions},
            {label: 'Sub-Segment Type', key: 'subSegmentType', options: subSegmentTypeOptions},
            {label: 'Client Classification', key: 'clientClassification', options: null}  
            ] as field}
            <div class="row">
                <label class="label-right {field.options ? 'mandatory-label' : ''}">{field.label}</label>

                {#if field.options} 
                <select 
                    bind:value={formData[field.key]}
                    class="input border-slate-400 flex-1 focus:border-blue-500 focus:ring-1 focus:ring-blue-200 transition-all cursor-pointer {errors.formData[field.key] ? 'border-red-500' : ''}"
                >
                    <option value="">Select...</option>
                    {#each field.options as option}
                    <option value={option}>{option}</option>
                    {/each}
                </select>
                {:else}
                <input 
                    bind:value={formData[field.key]}
                    class="input border-slate-400 flex-1 focus:border-blue-500 focus:ring-1 focus:ring-blue-200 transition-all {errors.formData[field.key] ? 'border-red-500' : ''}" 
                />
                {/if}
            </div>
        {/each}

      </div>
    </div>

    <!-- TABS -->
    <div class="flex items-center border-b border-slate-400 bg-gradient-to-b from-[#e8eef4] to-[#dde5ed] text-[11px]">
      {#each tabs as tab, index}
        <div 
          class="tab {activeTab === tab ? 'tab-active' : ''}"
          on:click={() => activeTab = tab}
          on:keypress={(e) => e.key === 'Enter' && (activeTab = tab)}
          role="tab"
          tabindex="0"
        >
          {tab}
        </div>
      {/each}
      <div class="ml-auto px-3 text-[10px] text-slate-600 font-medium">
        Tab {tabs.indexOf(activeTab) + 1} of {tabs.length}
      </div>
    </div>

    <div class="flex flex-1 overflow-hidden">
      <div class="flex-1 px-3 py-2 bg-white text-[11px] overflow-y-auto custom-scrollbar">
        {#if activeTab === 'Corporate'}
          <div class="section-header">Corporate Details</div>
          <div class="row mb-1">
            <label class="label-wide mandatory-label">Company Name</label>
            <input 
              bind:value={formData.companyName}
              class="input border-slate-400 flex-1 focus:border-blue-500 focus:ring-1 focus:ring-blue-200 transition-all {errors.formData.companyName ? 'border-red-500' : ''}" 
              placeholder="Enter company name" 
            />
          </div>

          <div class="grid grid-cols-2 gap-x-5 gap-y-1">
            <div>
              {#each [
                {label: 'Line Of Business More Info', key: 'lineOfBusinessMoreInfo'},
                {label: 'Nature Of Business', key: 'natureOfBusiness'},
                {label: 'Identification Type', key: 'identificationType'},
                {label: 'Registration No.', key: 'registrationNo'},
                {label: 'Registered At', key: 'registeredAt'},
                {label: 'Business Started Year', key: 'businessStartedYear', type: 'number'},
                {label: 'No Of Employees / Members', key: 'noOfEmployees', type: 'number'}
              ] as field}
                <div class="row">
                  <label class="label-wide {['natureOfBusiness','identificationType','registrationNo'].includes(field.key) ? 'mandatory-label' : ''}">{field.label}</label>
                  {#if field.key === 'identificationType'}
                    <select
                        bind:value={formData.identificationType}
                        class="input border-slate-400 flex-1 focus:border-blue-500 focus:ring-1 focus:ring-blue-200 transition-all cursor-pointer {errors.formData.identificationType ? 'border-red-500' : ''}"
                    >
                        <option value="">Select...</option>
                        <option>Certificate of Incorporation</option>
                        <option>Business License</option>
                        <option>Tax Registration</option>
                        <option>Government Issued ID</option>
                    </select>
                    {:else}
                    <input 
                        bind:value={formData[field.key]}
                        type={field.type || 'text'}
                        class="input border-slate-400 flex-1 focus:border-blue-500 focus:ring-1 focus:ring-blue-200 transition-all {['natureOfBusiness','registrationNo'].includes(field.key) ? (errors.formData[field.key] ? 'border-red-500' : '') : ''}" 
                        placeholder={field.type === 'number' && field.key === 'businessStartedYear' ? 'YYYY' : ''}
                    />
                    {/if}
                </div>
              {/each}
            </div>

            <div>
            {#each [
                { label: 'Line Of Business', key: 'lineOfBusiness' },
                { label: 'Date Of Registration', key: 'dateOfRegistration', type: 'date' },
                { label: 'Registered Office', key: 'registeredOffice' }
            ] as field}

                <div class="row">
                <!-- LABEL -->
                <label
                    class="label-narrow"
                    class:mandatory-label={field.key === 'lineOfBusiness'}
                >
                    {field.label}
                </label>

                <!-- INPUT / SELECT -->
                {#if field.key === 'lineOfBusiness'}
                    <select
                    bind:value={formData.lineOfBusiness}
                    class="input border-slate-400 flex-1 cursor-pointer
                        focus:border-blue-500 focus:ring-1 focus:ring-blue-200
                        {errors?.formData?.lineOfBusiness ? 'border-red-500' : ''}"
                    >
                    <option value="">Select...</option>
                    <option value="Proprietary">Proprietary</option>
                    <option value="Partnership">Partnership</option>
                    <option value="Private Limited">Private Limited</option>
                    <option value="Public Limited">Public Limited</option>
                    <option value="Government">Government</option>
                    </select>
                {:else}
                    <input
                    bind:value={formData[field.key]}
                    type={field.type || 'text'}
                    class="input border-slate-400 flex-1
                        focus:border-blue-500 focus:ring-1 focus:ring-blue-200"
                    />
                {/if}
                </div>
            {/each}
            </div>
          </div>

          <div class="row mt-1">
            <label class="label-wide">Comments</label>
            <textarea 
              bind:value={formData.comments}
              class="input border-slate-400 flex-1 focus:border-blue-500 focus:ring-1 focus:ring-blue-200 transition-all resize-none" 
              rows="2" 
              placeholder="Add comments..."
            ></textarea>
          </div>

          <div class="row mt-1">
            <label class="label-wide">Website</label>
            <input 
              bind:value={formData.website}
              type="url"
              class="input border-slate-400 flex-1 focus:border-blue-500 focus:ring-1 focus:ring-blue-200 transition-all" 
              placeholder="https://" 
            />
          </div>

          <div class="grid grid-cols-2 gap-x-5 gap-y-1 mt-1">
            <div>
              <div class="row">
                <label class="label-wide">Opened By</label>
                <input 
                  bind:value={formData.openedBy}
                  class="input border-slate-400 flex-1 focus:border-blue-500 focus:ring-1 focus:ring-blue-200 transition-all" 
                />
                <button 
                  class="search-btn" 
                  title="Search User"
                  on:click={() => handleSearch('Opened By')}
                >🔍</button>
              </div>

              <div class="row">
                <label class="label-wide mandatory-label">Relationship Manager</label>
                <select 
                    bind:value={formData.relationshipManager}
                    class="input border-slate-400 flex-1 focus:border-blue-500 focus:ring-1 focus:ring-blue-200 transition-all cursor-pointer {errors.formData.relationshipManager ? 'border-red-500' : ''}"
                    >
                    <option value="">Select...</option>
                    {#each relationshipManagerOptions as manager}
                        <option value={manager}>{manager}</option>
                    {/each}
                </select>

              </div>

              <div class="row">
                <label class="label-wide">TIN Number</label>
                <input 
                  bind:value={formData.tinNumber}
                  class="input border-slate-400 flex-1 focus:border-blue-500 focus:ring-1 focus:ring-blue-200 transition-all" 
                  placeholder="Enter TIN" 
                />
              </div>
            </div>

            <div>
              <div class="row">
                <label class="label-narrow mandatory-label">Opened On</label>
                <input 
                  bind:value={formData.openedOn}
                  type="date"
                  class="input border-slate-400 flex-1 focus:border-blue-500 focus:ring-1 focus:ring-blue-200 transition-all {errors.formData.openedOn ? 'border-red-500' : ''}" 
                />
              </div>
            </div>
          </div>

          <!-- BTS -->
          <div class="section-header mt-2">Behind The Scene</div>

          <div class="grid grid-cols-3 gap-3 bg-gradient-to-br from-slate-50 to-slate-100 border border-slate-300 p-3 text-[10.5px] rounded-sm shadow-inner">
            {#each [
              {label: 'Status', key: 'status'},
              {label: 'Created By', key: 'createdBy'},
              {label: 'Created On', key: 'createdOn'},
              {label: 'Open Date', key: 'openDate'},
              {label: 'Modified By', key: 'modifiedBy'},
              {label: 'Modified On', key: 'modifiedOn'},
              {label: 'Closed Date', key: 'closedDate'},
              {label: 'Supervised By', key: 'supervisedBy'},
              {label: 'Supervised On', key: 'supervisedOn'}
            ] as field}
              <div class="space-y-1">
                <div class="bts-row">
                  <span class="font-medium">{field.label}</span>
                  <input 
                    value={btsData[field.key]}
                    class="bts-input border-slate-300 bg-white" 
                    readonly 
                  />
                </div>
              </div>
            {/each}
          </div>

        {:else if activeTab === 'Address'}
        <div class="section-header">Address Information</div>
        <div class="grid grid-cols-2 gap-x-5 gap-y-1 mb-2">
            <div class="row">
            <label class="label-wide mandatory-label">Residential Address</label>
            <input 
                bind:value={addressData.residentialAddress} 
                class="input border-slate-400 flex-1 {errors.addressData.residentialAddress ? 'border-red-500' : ''}" 
                placeholder="Enter residential address" 
            />
            </div>

            <div class="row">
            <label class="label-wide">Business Address</label>
            <input 
                bind:value={addressData.businessAddress}
                class="input border-slate-400 flex-1" 
            />
            </div>

            <div class="row">
            <label class="label-wide">Office Address</label>
            <input 
                bind:value={addressData.officeAddress}
                class="input border-slate-400 flex-1" 
            />
            </div>

            <div class="row">
            <label class="label-wide mandatory-label">Mailing Address</label>
            <input 
                bind:value={addressData.mailingAddress} 
                class="input border-slate-400 flex-1 {errors.addressData.mailingAddress ? 'border-red-500' : ''}" 
                placeholder="Enter mailing address" 
            />
            </div>

            <div class="row">
            <label class="label-wide">Home County Address</label>
            <input 
                bind:value={addressData.homeCountyAddress}
                class="input border-slate-400 flex-1" 
            />
            </div>

            <div class="row">
            <label class="label-wide">Address 2</label>
            <input 
                bind:value={addressData.address2}
                class="input border-slate-400 flex-1" 
            />
            </div>
        </div>

        <div class="grid grid-cols-2 gap-x-5 gap-y-1">
            <div>
            <div class="row">
                <label class="label-wide mandatory-label">Country</label>
                <select
                    bind:value={addressData.country}
                    class="input border-slate-400 flex-1 cursor-pointer {errors.addressData.country ? 'border-red-500' : ''}"
                    on:change={() => {
                        addressData.region = '';
                        addressData.district = '';
                        addressData.ward = '';
                    }}
                    >
                    <option value="">Select Country...</option>
                    {#each countries as country}
                        <option value={country}>{country}</option>
                    {/each}
                </select>
            </div>

            <div class="row">
                <label class="label-wide mandatory-label">Region</label>
                <select
                    bind:value={addressData.region}
                    class="input border-slate-400 flex-1 cursor-pointer {errors.addressData.region ? 'border-red-500' : ''}"
                    disabled={!addressData.country}
                    on:change={() => {
                        addressData.district = '';
                        addressData.ward = '';
                    }}
                    >
                    <option value="">{addressData.country ? 'Select Region...' : 'Select Country First'}</option>
                    {#if addressData.country}
                        {#each regionsByCountry[addressData.country] || [] as region}
                        <option value={region}>{region}</option>
                        {/each}
                    {/if}
                </select>
            </div>

            <div class="row">
                <label class="label-wide mandatory-label">Ward</label>
                <select
                    bind:value={addressData.ward}
                    class="input border-slate-400 flex-1 cursor-pointer {errors.addressData.ward ? 'border-red-500' : ''}"
                    disabled={!addressData.district}
                    >
                    <option value="">{addressData.district ? 'Select Ward...' : 'Select District First'}</option>
                    {#if addressData.district}
                        {#each wardsByDistrict[addressData.district] || [] as ward}
                        <option value={ward}>{ward}</option>
                        {/each}
                    {/if}
                </select>

            </div>

            <div class="row">
                <label class="label-wide">Phone (Work)</label>
                <input 
                    bind:value={addressData.phoneWork}
                    class="input border-slate-400 flex-1" 
                />
            </div>

            <div class="row">
                <label class="label-wide">Fax No.</label>
                <input 
                    bind:value={addressData.faxNo}
                    class="input border-slate-400 flex-1" 
                />
            </div>

            <div class="row">
                <label class="label-wide">Land Mark</label>
                <input 
                    bind:value={addressData.landmark}
                    class="input border-slate-400 flex-1" 
                />
            </div>
            </div>

            <div>
            <div class="row">
                <label class="label-narrow">Street</label>
                <input 
                    bind:value={addressData.street}
                    class="input border-slate-400 flex-1" 
                />
            </div>

            <div class="row">
                <label class="label-narrow">Zip Code</label>
                <input 
                    bind:value={addressData.zipCode}
                    class="input border-slate-400 flex-1" 
                />
            </div>

            <div class="row">
                <label class="label-narrow">Phone (Home)</label>
                <input 
                    bind:value={addressData.phoneHome}
                    class="input border-slate-400 flex-1" 
                />
            </div>

            <div class="row">
                <label class="label-narrow mandatory-label">District</label>
                <select
                    bind:value={addressData.district}
                    class="input border-slate-400 flex-1 cursor-pointer {errors.addressData.district ? 'border-red-500' : ''}"
                    disabled={!addressData.region}
                    on:change={() => {
                        addressData.ward = '';
                    }}
                    >
                    <option value="">{addressData.region ? 'Select District...' : 'Select Region First'}</option>
                    {#if addressData.region}
                        {#each districtsByRegion[addressData.region] || [] as district}
                        <option value={district}>{district}</option>
                        {/each}
                    {/if}
                </select>
            </div>

            <div class="row">
                <label class="label-narrow mandatory-label">Mobile</label>
                <input 
                    bind:value={addressData.mobile} 
                    class="input border-slate-400 flex-1 {errors.addressData.mobile ? 'border-red-500' : ''}" 
                    placeholder="Enter mobile number" 
                />
            </div>

            <div class="row">
                <label class="label-narrow">Email ID</label>
                <input 
                    bind:value={addressData.emailId}
                    type="email" 
                    class="input border-slate-400 flex-1" 
                />
            </div>
            </div>
        </div>

        <div class="section-header mt-2">Behind The Scene</div>
        <div class="grid grid-cols-3 gap-3 bg-gradient-to-br from-slate-50 to-slate-100 border border-slate-300 p-3 text-[10.5px] rounded-sm shadow-inner">
            {#each [
            {label: 'Status', key: 'status'},
            {label: 'Created By', key: 'createdBy'},
            {label: 'Created On', key: 'createdOn'},
            {label: 'Open Date', key: 'openDate'},
            {label: 'Modified By', key: 'modifiedBy'},
            {label: 'Modified On', key: 'modifiedOn'},
            {label: 'Closed Date', key: 'closedDate'},
            {label: 'Supervised By', key: 'supervisedBy'},
            {label: 'Supervised On', key: 'supervisedOn'}
            ] as field}
            <div class="bts-row">
                <span class="font-medium">{field.label}</span>
                <input 
                    value={btsData[field.key]}
                    class="bts-input border-slate-300 bg-white" 
                    readonly 
                />
            </div>
            {/each}
        </div>


        {:else if activeTab === 'Special Offers'}
            <div class="section-header">Special Offers</div>

            <div class="flex flex-col gap-2 p-4">
                <div class="flex items-center gap-2">
                <input type="checkbox" bind:checked={specialOffers.canSendGreetings} id="greetings"/>
                <label for="greetings">Can Send Greetings</label>
                </div>

                <div class="flex items-center gap-2">
                <input type="checkbox" bind:checked={specialOffers.canSendAssociateOffer} id="associateOffer"/>
                <label for="associateOffer">Can Send Associate Special Offer</label>
                </div>

                <div class="flex items-center gap-2">
                <input type="checkbox" bind:checked={specialOffers.canSendOurOffers} id="ourOffers"/>
                <label for="ourOffers">Can Send Our Special Offers</label>
                </div>

                <div class="flex items-center gap-2">
                <input type="checkbox" bind:checked={specialOffers.statementOnline} id="statementOnline"/>
                <label for="statementOnline">Statement Online</label>
                </div>

                <div class="flex items-center gap-2">
                <input type="checkbox" bind:checked={specialOffers.mobileAlert} id="mobileAlert"/>
                <label for="mobileAlert">Mobile Alert</label>
                </div>
            </div>

            <div class="section-header mt-2">Behind The Scene</div>
            <div class="grid grid-cols-3 gap-3 bg-gradient-to-br from-slate-50 to-slate-100 border border-slate-300 p-3 text-[10.5px] rounded-sm shadow-inner">
                {#each [
                {label: 'Status', key: 'status'},
                {label: 'Created By', key: 'createdBy'},
                {label: 'Created On', key: 'createdOn'},
                {label: 'Open Date', key: 'openDate'},
                {label: 'Modified By', key: 'modifiedBy'},
                {label: 'Modified On', key: 'modifiedOn'},
                {label: 'Closed Date', key: 'closedDate'},
                {label: 'Supervised By', key: 'supervisedBy'},
                {label: 'Supervised On', key: 'supervisedOn'}
                ] as field}
                <div class="space-y-1">
                    <div class="bts-row">
                    <span class="font-medium">{field.label}</span>
                    <input 
                        value={btsData[field.key]}
                        class="bts-input border-slate-300 bg-white" 
                        readonly 
                    />
                    </div>
                </div>
                {/each}
            </div>



        {:else if activeTab === "Directors' Details"}
            <div class="section-header">Personal Details</div>

            <div class="overflow-auto p-4">
                <table class="w-full text-[11px] border-collapse border border-slate-300">
                <thead class="bg-slate-200">
                    <tr>
                    <th class="border border-slate-300 px-2 py-1 text-left">Client Name</th>
                    <th class="border border-slate-300 px-2 py-1 text-left">Relation</th>
                    <th class="border border-slate-300 px-2 py-1 text-left">Share (%)</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                    <td class="border border-slate-300 px-2 py-1 text-center" colspan="3">No records to display</td>
                    </tr>
                </tbody>
                </table>
            </div>

            <div class="section-header mt-2">Behind The Scene</div>
            <div class="grid grid-cols-3 gap-3 bg-gradient-to-br from-slate-50 to-slate-100 border border-slate-300 p-3 text-[10.5px] rounded-sm shadow-inner">
                {#each [
                {label: 'Status', key: 'status'},
                {label: 'Created By', key: 'createdBy'},
                {label: 'Created On', key: 'createdOn'},
                {label: 'Open Date', key: 'openDate'},
                {label: 'Modified By', key: 'modifiedBy'},
                {label: 'Modified On', key: 'modifiedOn'},
                {label: 'Closed Date', key: 'closedDate'},
                {label: 'Supervised By', key: 'supervisedBy'},
                {label: 'Supervised On', key: 'supervisedOn'}
                ] as field}
                <div class="space-y-1">
                    <div class="bts-row">
                    <span class="font-medium">{field.label}</span>
                    <input 
                        value={btsData[field.key]}
                        class="bts-input border-slate-300 bg-white" 
                        readonly 
                    />
                    </div>
                </div>
                {/each}
            </div>
        {/if}
      </div>

      <!-- SIDE PANEL BUTTONS -->
        <div class="w-28 bg-gradient-to-b from-[#dde5ed] to-[#c8d4e0] border-l border-slate-400 p-2 flex flex-col gap-2">
            <!-- Tab Navigation Arrows -->
            <div class="flex gap-1">
                <button 
                    class="win7-btn flex-1" 
                    on:click={goToPreviousTab}
                    disabled={tabs.indexOf(activeTab) === 0}
                    title="Previous Tab"
                >
                    ◄
                </button>
                <button 
                    class="win7-btn flex-1" 
                    on:click={goToNextTab}
                    disabled={tabs.indexOf(activeTab) === tabs.length - 1}
                    title="Next Tab"
                >
                    ►
                </button>
            </div>
            
            <div class="border-t border-slate-400 my-1"></div>
            
            <button class="win7-btn" on:click={openModal.bind(null, 'View', 'Viewing record (dummy).')}>View</button>
            <button class="win7-btn" on:click={addDirector}>Add</button>
            <button class="win7-btn" on:click={editSpecialOffers}>Edit</button>
            <button class="win7-btn" on:click={openModal.bind(null, 'Close', 'Closing record (dummy).')}>Close</button>
            <button
                class="win7-btn"
                on:click={() =>
                    showToastWithAction(
                    'Populate the form with dummy data?',
                    () => {
                        fillDummyData();
                        toast.show = false;
                    },
                    'Load Dummy Data',
                    'info'
                    )
                }
                >
                Dummy Data
            </button>
            <button 
                class="win7-btn-primary" 
                on:click={saveFormData} 
                disabled={!isFormValid}
                title={!isFormValid ? 'Fill all mandatory fields to save' : 'Save form'}
                >
                Save
            </button>
            <button class="win7-btn" on:click={cancelForm}>Cancel</button>
        </div>
    </div>
  </div>
</div>

{#if toast.show}
  <div
    class="fixed bottom-5 right-5 w-72 px-4 py-3 text-[11px] rounded shadow-xl border flex flex-col gap-2
      {toast.type === 'success'
        ? 'bg-green-50 border-green-400 text-green-800'
        : toast.type === 'error'
        ? 'bg-red-50 border-red-400 text-red-800'
        : 'bg-blue-50 border-blue-400 text-blue-800'}"
  >
    <div>{toast.message}</div>

    {#if toast.action}
      <div class="flex justify-end gap-2">
        <button
          class="win7-btn-primary px-3 py-1"
          on:click={toast.action}
        >
          {toast.actionLabel}
        </button>

        <button
          class="win7-btn px-3 py-1"
          on:click={() => (toast.show = false)}
        >
          Cancel
        </button>
      </div>
    {/if}
  </div>
{/if}

{#if showModal}
  <div class="modal-overlay" on:click={closeModal}>
    <div class="modal-window" on:click|stopPropagation>
      <div class="modal-header {modalType}">
        <span>{modalTitle}</span>
        <button class="modal-close-btn" on:click={closeModal}>✕</button>
      </div>
      <div class="modal-body">
        <p>{modalContent}</p>
      </div>
      <div class="modal-footer">
        <button class="win7-btn-primary" on:click={closeModal}>OK</button>
      </div>
    </div>
  </div>
{/if}


<style>
  * { 
    font-family: 'Segoe UI', Tahoma, sans-serif;
    outline: none;
  }

  .required { 
    color: #dc2626; 
    font-weight: 600; 
  }

  .row { 
    display: flex; 
    align-items: center; 
    gap: 0.6rem;
    padding: 2px;
    margin: -2px;
    border-radius: 3px;
    transition: background-color 0.2s ease;
  }

  .row:focus-within {
    background-color: rgba(37, 99, 235, 0.03);
  }

  .label-left { 
    width: 6.5rem; 
    font-weight: 500; 
    color: #334155; 
  }
  
  .label-right { 
    width: 9rem; 
    font-weight: 500; 
    color: #334155; 
  }
  
  .label-wide { 
    width: 11rem; 
    text-align: right; 
    font-weight: 500; 
    color: #334155; 
  }
  
  .label-narrow { 
    width: 8rem; 
    text-align: right; 
    font-weight: 500; 
    color: #334155; 
  }

  .mandatory-label {
    font-weight: 700;
    color: #2563eb;
  }


  .input {
    border-width: 1px;
    padding: 2px 6px;
    background: white;
    border-radius: 2px;
    transition: all 0.2s ease;
  }

  .input:focus {
    box-shadow: inset 0 0 0 1px #2563eb;
    outline: none;
  }


  .input:hover:not(:disabled):not(:read-only) {
    border-color: #64748b;
    background: #fafbfc;
  }

  .input:disabled,
  .input:read-only {
    background: #f8fafc;
    color: #64748b;
    cursor: not-allowed;
  }

  .bts-input {
    border-width: 1px;
    padding: 1px 5px;
    width: 90px;
    border-radius: 2px;
    font-size: 10px;
    text-align: center;
  }

  .bts-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 6px;
    color: #475569;
  }

  .search-btn { 
    cursor: pointer; 
    color: #2563eb;
    padding: 2px 6px;
    border-radius: 2px;
    transition: all 0.2s;
    background: linear-gradient(#f5f5f5, #e0e0e0);
    border: 1px solid #cbd5e1;
  }

  .search-btn:hover {
    background: linear-gradient(#e0e0e0, #d4d4d4);
    transform: scale(1.05);
  }

  .search-btn:active {
    transform: scale(0.98);
  }

  .tab {
    padding: 4px 12px;
    border-right: 1px solid #94a3b8;
    color: #475569;
    cursor: pointer;
    transition: all 0.2s;
  }

  .tab:hover:not(.tab-active) {
    background: rgba(255, 255, 255, 0.3);
  }

  .tab-active {
    background: white;
    font-weight: 600;
    color: #1e293b;
    box-shadow: inset 0 2px 4px rgba(0, 0, 0, 0.05);
  }

  .section-header {
    background: linear-gradient(135deg, #5b9bd5 0%, #4a8fd5 100%);
    color: white;
    padding: 2px 8px;
    font-weight: 600;
    border: 1px solid #2563eb;
    margin-bottom: 4px;
    border-radius: 2px;
    box-shadow: 0 1px 2px rgba(0, 0, 0, 0.1);
    letter-spacing: 0.01em;
  }

  .title-btn {
    width: 18px;
    height: 18px;
    border: 1px solid #94a3b8;
    background: linear-gradient(#f8fafc, #e2e8f0);
    font-size: 9px;
    cursor: pointer;
    border-radius: 2px;
  }

  .title-btn-close {
    width: 18px;
    height: 18px;
    background: linear-gradient(#ef4444, #dc2626);
    color: white;
    font-size: 9px;
    border: 1px solid #b91c1c;
    cursor: pointer;
    border-radius: 2px;
  }

  .win7-btn {
    background: linear-gradient(180deg, #f5f5f5 0%, #e0e0e0 100%);
    border: 1px solid #9ca3af;
    padding: 6px;
    font-size: 11px;
    font-weight: 500;
    cursor: pointer;
    border-radius: 3px;
    transition: all 0.15s;
    box-shadow: 0 1px 2px rgba(0, 0, 0, 0.1);
  }

  .win7-btn:hover {
    background: linear-gradient(180deg, #ffffff 0%, #e8e8e8 100%);
    border-color: #6b7280;
  }

  .win7-btn:active {
    background: linear-gradient(180deg, #d4d4d4 0%, #e0e0e0 100%);
    box-shadow: inset 0 1px 2px rgba(0, 0, 0, 0.1);
  }

  .win7-btn:disabled {
    background: linear-gradient(180deg, #e8e8e8 0%, #d4d4d4 100%);
    border-color: #d1d5db;
    color: #9ca3af;
    cursor: not-allowed;
    opacity: 0.6;
  }

  .win7-btn-primary {
    background: linear-gradient(180deg, #5b9bd5 0%, #4178be 100%);
    border: 1px solid #1e40af;
    color: white;
    padding: 6px;
    font-size: 11px;
    font-weight: 600;
    cursor: pointer;
    border-radius: 3px;
    transition: all 0.15s;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.15);
  }

  .win7-btn-primary:hover {
    background: linear-gradient(180deg, #6da9dc 0%, #4a8fd5 100%);
    box-shadow: 0 3px 6px rgba(0, 0, 0, 0.2);
  }

  .win7-btn-primary:active {
    background: linear-gradient(180deg, #4178be 0%, #3b6ca8 100%);
    box-shadow: inset 0 1px 3px rgba(0, 0, 0, 0.2);
  }

  .win7-btn-primary:disabled {
    background: linear-gradient(180deg, #a5b4fc 0%, #818cf8 100%);
    border-color: #6366f1;
    cursor: not-allowed;
    opacity: 0.7;
    box-shadow: none;
  }


  /* Custom scrollbar */
  .custom-scrollbar::-webkit-scrollbar {
    width: 14px;
  }

  .custom-scrollbar::-webkit-scrollbar-track {
    background: #f1f5f9;
    border-left: 1px solid #cbd5e1;
  }

  .custom-scrollbar::-webkit-scrollbar-thumb {
    background: linear-gradient(#cbd5e1, #94a3b8);
    border: 2px solid #f1f5f9;
    border-radius: 7px;
  }

  .custom-scrollbar::-webkit-scrollbar-thumb:hover {
    background: linear-gradient(#94a3b8, #64748b);
  }

  /* Subtle animations */
  @keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
  }

  .section-header {
    animation: fadeIn 0.3s ease-in;
  }

  .bts-input {
    pointer-events: none;
 }

  select:has(option[value=""]:checked) {
    color: #64748b;
 }
    .modal-overlay {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background: rgba(30, 41, 59, 0.6);
        display: flex;
        justify-content: center;
        align-items: center;
        z-index: 50;
    }

    .modal-window {
        background: #f3f5f7;
        border: 1px solid #94a3b8;
        width: 400px;
        border-radius: 4px;
        box-shadow: 0 4px 12px rgba(0,0,0,0.2);
        overflow: hidden;
        display: flex;
        flex-direction: column;
    }

    .modal-header {
        background: #2563eb;
        color: white;
        padding: 8px 12px;
        font-weight: 600;
        display: flex;
        justify-content: space-between;
        align-items: center;
    }

    .modal-header.info {
        background: #2563eb;
    }

    .modal-header.success {
        background: #16a34a;
    }

    .modal-header.error {
        background: #dc2626;
    }

    .modal-close-btn {
        background: transparent;
        border: none;
        color: white;
        font-size: 16px;
        cursor: pointer;
    }

    .modal-body {
        padding: 16px;
        font-size: 13px;
        color: #1e293b;
    }

    .modal-footer {
        padding: 8px 12px;
        display: flex;
        justify-content: flex-end;
        border-top: 1px solid #cbd5e1;
        background: #e8eef4;
    }

    .border-red-500 {
      border-color: #dc2626 !important;
    }
    


</style>